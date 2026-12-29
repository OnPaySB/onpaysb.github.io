# OnPay Webhook

## Introduction
---

The webhook will send HTTP POST request to the specified URL. Each order form or prospect form can be set with their own unique webhook URL.

A webhook request will contain data in JSON format with `application/json` header. A webhook request will always contain `token` and `event_type` fields.

A `token` field can be used for verification purpose while an `event_type` field can be used to determine event type of the webhook.

The URL must respond with HTTP status code `200 OK` if the data is received successfully.

A webhook request will timeout after 30 seconds. If the first attempt is unsuccessful, the system will retry up to 4 times (in 5 minutes, 15 minutes, 1 hour and 5 hours).

You can activate webhook function and get the token at **Tetapan > Sistem > API & Webhook** in your account.

<br>

## Events
---

### `sale.created`
Data will be sent to the webhook URL when a sale record is created, after an order is received by the system.

### `sale.confirmed`
Data will be sent to the webhook URL when a sale record is confirmed.

### `sale.canceled`
Data will be sent to the webhook URL when a confirmed sale record is canceled.

### `prospect.created`
Data will be sent to the webhook URL when a prospect form is submitted. If the prospect already exists in the same group, the existing record will be updated and the `id` remains the same.

<br>

## Code Example
---
The following code is for handling webhook on your part, using PHP.

```php
<?php
$webhook_token = 'your token here';

$raw_data = file_get_contents('php://input');
$data = json_decode($raw_data, true);

if (hash_equals($webhook_token, $data['token'])) {
    if ($data['event_type'] === 'sale.created') {
        # Do your process here
    } elseif ($data['event_type'] === 'sale.confirmed') {
        # Do your process here
    } elseif ($data['event_type'] === 'sale.canceled') {
        # Do your process here
    } elseif ($data['event_type'] === 'prospect.created') {
        # Do your process here
    }
}
?>

```

<br>

## Example Data
---
The following code is example data for the webhook request.

```json
{
    "token": "your token here",
    "event_type": "sale.confirmed",
    "sale": {
        "id": 0,
        "uid": "asd",
        "form_id": 3,
        "client_fullname": "Client Name",
        "client_email": "client@email.address",
        "client_phone_number": null,
        "client_address_type": "detailed",
        "client_address": null,
        "client_address_line_1": null,
        "client_address_line_2": null,
        "client_address_line_3": null,
        "client_address_line_4": null,
        "client_address_code": null,
        "client_address_city": null,
        "client_address_state": null,
        "client_address_country": null,
        "extra_field_1": null,
        "extra_field_2": null,
        "extra_field_3": null,
        "products": [
            {
                "id": 1,
                "code": "P001",
                "name": "Product Name",
                "value_type": "fixed",
                "price_type": "progressive",
                "price": "2000.00",
                "commission": "1.00",
                "weight": "0.500",
                "quantity": 1,
                "subtotal_price": "2000.00",
                "subtotal_commission": "1.00",
                "subtotal_weight": "0.500"
            }
        ],
        "coupon_code": null,
        "coupon_type": null,
        "coupon_effect": null,
        "coupon_value": "0.00",
        "shipping_enabled": true,
        "shipping_region": null,
        "shipping_courier": null,
        "shipping_tracking_code": null,
        "shipping_status": 0,
        "tax_name": "sst",
        "tax_registration_number": "abc123",
        "tax_rate": "8.00",
        "tax_type": "exclusive",
        "tax_include_shipping_cost": true,
        "payment_method": "banks",
        "payment_bank_name": "Maybank",
        "payment_bank_channel": "ob",
        "payment_at": "2025-07-21 12:00:55",
        "payment_note": null,
        "payment_proof": null,
        "payment_gateway_log": [
        ],
        "invoice_number": "13",
        "invoice_date": "2025-07-21",
        "invoice_filename": "https://test.onpay.my/order/invoice/invoice-0123456789.pdf",
        "total_quantity": 1,
        "total_price": "2000.00",
        "total_commission": "1.00",
        "total_weight": "0.500",
        "discount_amount": "0.00",
        "shipping_cost": "0.00",
        "tax_amount": "160.00",
        "total_amount_before_rounding_adjustment": "2160.00",
        "rounding_adjustment": 0,
        "total_amount": "2160.00",
        "handling_charge": "0.00",
        "type": "product",
        "method": "direct",
        "status": 0,
        "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/528.12 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/528.12",
        "ip_address": "10.20.30.40",
        "agent_id": 0,
        "agent_username": null,
        "commission_status": 0,
        "confirmed_at": "2025-02-29T12:01:14+08:00",
        "created_at": "2025-02-29T12:01:14+08:00",
        "updated_at": "2025-02-29T12:01:14+08:00"
    }
}
```

Example data for `prospect.created`:

```json
{
    "token": "your token here",
    "event_type": "prospect.created",
    "prospect": {
        "id": 123,
        "group_id": 5,
        "group_name": "Prospect Group Name",
        "name": "Prospect Name",
        "email": "prospect@email.address",
        "phone_number": "60123456789",
        "extra_field_1": "",
        "extra_field_2": "",
        "extra_field_3": ""
    }
}
```
