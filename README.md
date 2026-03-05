# MyParcel.com SDK

[![Packagist](https://img.shields.io/packagist/v/myparcelcom/api-sdk.svg)](https://packagist.org/packages/myparcelcom/api-sdk)
[![GitHub Actions](https://github.com/myparcelcom/api-sdk-php/actions/workflows/ci.yml/badge.svg)](https://github.com/myparcelcom/api-sdk-php/actions)

The MyParcel.com SDK is a PHP library that can be used to easily communicate with the MyParcel.com API.
For full API docs, see [MyParcel.com Docs](https://docs.myparcel.com/php-sdk.html).

## Requirements

- PHP `^8.0`
- A PSR-18 HTTP client discoverable by `php-http/discovery`

If no HTTP client can be discovered at runtime, install one (for example `php-http/guzzle7-adapter` or `php-http/curl-client`).

## Installation

```bash
composer require myparcelcom/api-sdk
```

## Quick Start

```php
<?php

use MyParcelCom\ApiSdk\Authentication\ClientCredentials;
use MyParcelCom\ApiSdk\MyParcelComApi;

$api = (new MyParcelComApi()) // Defaults to https://sandbox-api.myparcel.com
    ->authenticate(new ClientCredentials(
        $_ENV['MYPARCELCOM_CLIENT_ID'],
        $_ENV['MYPARCELCOM_CLIENT_SECRET']
        // Optional auth base URI (defaults to https://sandbox-auth.myparcel.com)
    ));
```

## Shipment Workflow

Create and save a shipment:

```php
<?php

use MyParcelCom\ApiSdk\Resources\Address;
use MyParcelCom\ApiSdk\Resources\PhysicalProperties;
use MyParcelCom\ApiSdk\Resources\Shipment;

$recipient = (new Address())
    ->setFirstName('Bobby')
    ->setLastName('Tables')
    ->setStreet1('Newbourne Hill')
    ->setCity('Birmingham')
    ->setPostalCode('B48 7QN')
    ->setCountryCode('GB');

$physicalProperties = (new PhysicalProperties())
    ->setWeight(500); // grams by default

$shipment = (new Shipment())
    ->setRecipientAddress($recipient)
    ->setPhysicalProperties($physicalProperties);

$created = $api->createShipment($shipment);
```

What the SDK fills automatically when possible:

- If `shop` is not set, `createShipment()` uses the default shop.
- If `sender_address` is not set, it uses the shop sender address, then shipment return address, then shop return address.
- If `return_address` is not set, it uses the shop return address, then shipment sender address.

Register immediately with the carrier (returns files/base64 label data in one call):

```php
$registered = $api->createAndRegisterShipment($shipment);
```

## Service Rates and Volumetric Weight

```php
$rates = $api->getServiceRatesForShipment($shipment);
```

`PhysicalProperties::getVolumetricWeight()` behavior:

- Returns the explicitly set volumetric weight when available.
- Otherwise calculates `ceil(length * width * height / 4000)` when all dimensions are set.
- Returns `null` when dimensions are incomplete.

## Tracking URLs

```php
$shipment = $api->getShipment('shipment-id');

$trackingUrl = $shipment->getTrackingUrl();
$trackingPageUrl = $shipment->getTrackingPageUrl();
```

`tracking_page_url` is available on shipment resources/proxies and is useful for storefront-facing tracking links.

## Address Notes

`Address` supports nullable fields such as `street2`, `streetNumber`, `streetNumberSuffix`, `postalCode`, `city`, and contact fields. API-side validation rules still apply based on destination and service.

## Troubleshooting

- `InvalidResourceException`:
  - Missing required shipment data (for example recipient address or weight).
  - Calling `updateShipment()` on a shipment without an id.
- `AuthenticationException`:
  - Invalid client credentials or unreachable auth server.
- `RequestException`:
  - Non-2xx API responses.
  - Carrier-specific pickup/dropoff lookup failures when a specific carrier is requested.

For idempotent shipment creation, pass an idempotency key:

```php
$created = $api->createShipment($shipment, 'your-stable-key');
```

## Contributor Setup

Install dependencies and run tests:

```bash
composer install
composer test
```

Docker-based workflow (repo scripts):

```bash
./mp.sh composer install
./mp.sh test
```

Code style checks:

```bash
composer check-style
composer fix-style
```
