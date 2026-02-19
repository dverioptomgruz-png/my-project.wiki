# Расписание публикации и ставки — Blueprint

> Техническая спецификация внедрения расписания (DateBegin/DateEnd) и управления ставками (Promo/PromoAutoOptions/PromoManualOptions) в модуль автозагрузки.

---

## Концепция

Пользователь при создании объявления в нашей системе заполняет **3 простых поля**:

1. **Когда опубликовать** — дата и время (DateBegin)
2. **Тип ставки** — выбор: `Авто` или `Ручная` (или без ставки)
3. **Бюджет / Цена за действие** — число в рублях + города (если товары)

На выходе XML-фид содержит готовые параметры `<DateBegin>`, `<Promo>`, `<PromoAutoOptions>` / `<PromoManualOptions>`, `<AdStatus>` — объявление публикуется по расписанию и сразу с продвижением.

---

## Шаг 1. Изменения в schema.prisma

Добавить поля в модель `AutoloadItem` (после `dateEnd`):

```prisma
model AutoloadItem {
  // ... существующие поля ...
  dateBegin       DateTime?
  dateEnd         DateTime?

  // === НОВЫЕ ПОЛЯ: Ставки и продвижение ===
  promo           String?   // Manual | Auto_1 | Auto_7 | Auto_30 | null
  promoAutoOptions String?  // "Москва|20000\nСПб|15000" или "|20000"
  promoManualOptions String? // "Москва|2000|20000\nСПб|1000|10000"
  promoBid        Int?      // Для комиссии (посуточная аренда)
  promoPeriod     Int?      // Период комиссии в днях

  // ... остальные поля ...
}
```

### Миграция

```bash
cd backend
npx prisma migrate dev --name add_promo_bidding_fields
```

---

## Шаг 2. Правила Авито (из документации)

### DateBegin — расписание публикации

Форматы даты:
- `dd.MM.yyyy` — публикация в начале дня по Москве
- `dd.MM.yyyy HH:mm` — с точностью до часа
- `YYYY-MM-DDTHH:mm:ss+03:00` — ISO 8601 с часовым поясом

**Важно:** Публикация по DateBegin НЕ зависит от расписания загрузки файла.

### Promo — настройка цены целевого действия

Доступна для **Товаров** (оплата за просмотры) и **Услуг**.

| Значение Promo | Описание |
|---|---|
| `Manual` | Ручной режим — сам задаёшь цену за действие и лимит |
| `Auto_1` | Авто на 1 день |
| `Auto_7` | Авто на 7 дней |
| `Auto_30` | Авто на 30 дней |

### PromoAutoOptions (если Promo = Auto_*)

Формат: `Город|Бюджет` (через перенос строки для нескольких городов)

```
Москва|30000
Санкт-Петербург|20000
```

Если без города (для региона размещения): `|20000`

### PromoManualOptions (если Promo = Manual)

Формат: `Город|ЦенаЗаДействие|ЛимитВДень`

```
Москва|2000|20000
Новосибирск|1000|10000
```

Без города: `|1000|10000`

### AdStatus — услуги продвижения

| Значение | Описание |
|---|---|
| `Free` | Без продвижения |
| `x2_1` | До 2x просмотров на 1 день |
| `x2_7` | До 2x просмотров на 7 дней |
| `x5_1` | До 5x просмотров на 1 день |
| `x10_7` | До 10x просмотров на 7 дней |
| `Highlight` | Выделение цветом (7 дней) |
| `XL` | XL-объявление (7 дней) |

> **Promo и AdStatus(x2/x5/x10) нельзя одновременно!** Но Promo + Highlight или XL — можно.

---

## Шаг 3. Обновить autoload.service.ts

### 3.1 Обновить createItem и updateItem

Добавить новые поля в тип данных:

```typescript
async createItem(data: {
  // ... существующие поля ...
  dateBegin?: Date;
  dateEnd?: Date;
  // НОВЫЕ:
  promo?: string;          // Manual | Auto_1 | Auto_7 | Auto_30
  promoAutoOptions?: string;
  promoManualOptions?: string;
  promoBid?: number;
  promoPeriod?: number;
}) {
  // ... валидация ...
  return this.prisma.autoloadItem.create({
    data: {
      // ... + новые поля
      promo: data.promo,
      promoAutoOptions: data.promoAutoOptions,
      promoManualOptions: data.promoManualOptions,
      promoBid: data.promoBid,
      promoPeriod: data.promoPeriod,
    },
  });
}
```

### 3.2 Добавить метод generateXmlFeed

```typescript
async generateXmlFeed(feedId: string): Promise<string> {
  const feed = await this.prisma.autoloadFeed.findUnique({
    where: { id: feedId },
  });
  if (!feed) throw new NotFoundException('Feed not found');

  const items = await this.prisma.autoloadItem.findMany({
    where: {
      projectId: feed.projectId,
      isActive: true,
      status: { in: ['draft', 'active'] },
      ...(feed.categoryIds.length > 0
        ? { categoryId: { in: feed.categoryIds } }
        : {}),
    },
    include: { category: true },
  });

  let xml = '<?xml version="1.0" encoding="UTF-8"?>\n';
  xml += '<Ads formatVersion="3" target="Avito.ru">\n';

  for (const item of items) {
    xml += '  <Ad>\n';
    xml += `    <Id>${item.externalId}</Id>\n`;
    xml += `    <Title>${this.escXml(item.title)}</Title>\n`;
    xml += `    <Description><![CDATA[${item.description || ''}]]></Description>\n`;
    xml += `    <Price>${item.price}</Price>\n`;
    xml += `    <Category>${this.escXml(item.category?.nameRu || '')}</Category>\n`;

    if (item.address) xml += `    <Address>${this.escXml(item.address)}</Address>\n`;
    if (item.contactPhone) xml += `    <ContactPhone>${item.contactPhone}</ContactPhone>\n`;
    if (item.condition) xml += `    <Condition>${item.condition}</Condition>\n`;

    // === РАСПИСАНИЕ ===
    if (item.dateBegin) {
      xml += `    <DateBegin>${this.formatDate(item.dateBegin)}</DateBegin>\n`;
    }
    if (item.dateEnd) {
      xml += `    <DateEnd>${this.formatDate(item.dateEnd)}</DateEnd>\n`;
    }

    // === СТАВКИ / ПРОДВИЖЕНИЕ ===
    if (item.adStatus && item.adStatus !== 'Free') {
      xml += `    <AdStatus>${item.adStatus}</AdStatus>\n`;
    }
    if (item.listingFee) {
      xml += `    <ListingFee>${item.listingFee}</ListingFee>\n`;
    }

    // Promo (цена целевого действия)
    if (item.promo) {
      xml += `    <Promo>${item.promo}</Promo>\n`;

      if (item.promo.startsWith('Auto') && item.promoAutoOptions) {
        xml += `    <PromoAutoOptions>${this.escXml(item.promoAutoOptions)}</PromoAutoOptions>\n`;
      }
      if (item.promo === 'Manual' && item.promoManualOptions) {
        xml += `    <PromoManualOptions>${this.escXml(item.promoManualOptions)}</PromoManualOptions>\n`;
      }
    }

    // Комиссия (посуточная аренда)
    if (item.promoBid && item.promoPeriod) {
      xml += `    <PromoBid>${item.promoBid}</PromoBid>\n`;
      xml += `    <PromoPeriod>${item.promoPeriod}</PromoPeriod>\n`;
    }

    // Фото
    if (item.imageUrls?.length > 0) {
      xml += '    <Images>\n';
      for (const url of item.imageUrls) {
        xml += `      <Image url="${this.escXml(url)}" />\n`;
      }
      xml += '    </Images>\n';
    }

    // Динамические поля категории
    if (item.categoryFields) {
      const fields = item.categoryFields as Record<string, any>;
      for (const [key, val] of Object.entries(fields)) {
        if (val !== null && val !== undefined && val !== '') {
          xml += `    <${key}>${this.escXml(String(val))}</${key}>\n`;
        }
      }
    }

    xml += '  </Ad>\n';
  }

  xml += '</Ads>';

  // Сохранить URL фида
  await this.prisma.autoloadFeed.update({
    where: { id: feedId },
    data: {
      itemCount: items.length,
      lastGeneratedAt: new Date(),
    },
  });

  return xml;
}

private escXml(s: string): string {
  return s
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

private formatDate(d: Date): string {
  const pad = (n: number) => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth() + 1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}`;
}
```

---

## Шаг 4. Эндпоинты (autoload.controller.ts)

```typescript
// Генерация XML-фида
@Get('feeds/:feedId/xml')
async generateFeedXml(@Param('feedId') feedId: string, @Res() res: Response) {
  const xml = await this.autoloadService.generateXmlFeed(feedId);
  res.set('Content-Type', 'application/xml');
  res.send(xml);
}
```

---

## Шаг 5. Пример XML на выходе

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Ads formatVersion="3" target="Avito.ru">
  <Ad>
    <Id>door-001</Id>
    <Title>Дверь межкомнатная экошпон</Title>
    <Description><![CDATA[Качественная дверь...]]></Description>
    <Price>4500</Price>
    <Category>Двери</Category>
    <Address>Москва, ул. Строителей 5</Address>
    <DateBegin>25.02.2026 09:00</DateBegin>
    <Promo>Auto_7</Promo>
    <PromoAutoOptions>Москва|20000
Санкт-Петербург|15000</PromoAutoOptions>
    <AdStatus>Highlight</AdStatus>
    <ListingFee>PackageSingle</ListingFee>
    <Images>
      <Image url="https://example.com/photo1.jpg" />
    </Images>
  </Ad>
</Ads>
```

---

## Шаг 6. UX — простая форма для пользователя

На фронтенде при создании объявления показать 3 секции:

### Секция "Расписание"
- Поле: Дата публикации (DatePicker + TimePicker)
- Поле: Дата снятия (DatePicker, необязательно)

### Секция "Продвижение"
- Переключатель: `Без продвижения` | `Авто-ставка` | `Ручная ставка`
- Если Авто: выбор периода (1/7/30 дней) + бюджет + города
- Если Ручная: цена за действие + лимит в день + города
- Чекбоксы: Highlight, XL (совместимы с Promo)

### Секция "Города" (для Товаров)
- Динамический список: Город + Бюджет (или Город + Цена + Лимит)
- Кнопка "Добавить город"
- Если город не указан — применяется к региону размещения

---

## Чеклист внедрения
- [x] Добавить поля в schema.prisma (AutoloadItem) — `c10af75`
- [ ] Запустить миграцию Prisma (`npx prisma migrate dev --name add_promo_bidding_fields`)
- [x] Обновить createItem / updateItem в autoload.service.ts — `601e743`
- [x] Добавить метод generateXmlFeed в autoload.service.ts — `601e743`
- [x] Добавить эндпоинт GET /feeds/:feedId/xml — `5d68290`
- [x] Frontend: items page with scheduling & bidding UI -- `f66f3b9`
- [ ] Тесты: проверить XML на валидаторе Авито
- [x] Fix nginx server_name to 193.42.125.114 -- `a234c45`
- [ ] Deploy to server: `cd /root/my-project && git pull && docker compose -f docker-compose.production.yml up -d --build`
- [ ] Run Prisma migration on server: `docker exec backend npx prisma migrate dev --name add_promo_bidding_fields`

---

[<- На главную](Home)