# How to Set Up Proxies in Guzzle: PHP Tutorial

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is a Guzzle proxy?](#what-is-a-guzzle-proxy)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is a Guzzle proxy?

Guzzle is the HTTP client most PHP projects reach for, and a Guzzle proxy is simply a proxy server
configured through its `proxy` request option. Set it on a single call and that one request is
routed through the proxy; set it in the client constructor and every request the client makes
follows the same route.

Guzzle accepts either a single URI or an array keyed by scheme, which is what makes it
straightforward to send HTTP and HTTPS traffic through different endpoints, or to exclude hosts
with `no`. This PHP tutorial walks through installing Guzzle with Composer, then configuring
[Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877) with both username authentication
and IP whitelisting.

## Introduction

Guzzle is a PHP HTTP client meant to facilitate HTTP requests sending and integration with web services. Its simple interface allows for building query strings, streaming large uploads and downloads, and more. With Guzzle, you no longer need to bother with stream contexts, cURL options, or sockets. 

In this tutorial, we’ll review each step required to set up Oxylabs’ proxies with Guzzle.

## Installing Guzzle

First, we will learn how to install Guzzle using composer. If you don't have composer installed, you can follow the below instructions to install it. 

### Install Composer

Download `composer` installer using the following command:

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

Next, we will have to run the installer using the below command:

```bash
php composer-setup.php
```

Lastly, we will have to move the binary to PATH:

```bash
sudo mv composer.phar /usr/local/bin/composer
```

### Install Guzzle

Now that we have installed `composer`, we can use it to install Guzzle in our PHP project. We can simply run the following command:

```bash
composer require guzzlehttp/guzzle
```

Once we execute the above command, it will start installing the `guzzle` and its dependencies.

## Integrating Proxies

In this section, we will learn how to integrate proxies with `guzzle`. 

**Step 1:** First, let's import the freshly installed library:

```php
require_once 'vendor/autoload.php';
use GuzzleHttp\Client;
```

**Step 2:** Now, we can make a `GET` request by creating a `client` object:

```php
$client = new Client();
$client->request('GET', 'https://ip.oxylabs.io/location', 
    ['proxy' => 'http://username:password@<proxy_address>:<port>']);
```

As you can see, we are initiating a `Client` object and then using it to send a GET request to the <https://ip.oxylabs.io/location> website. We are also passing the `proxy` as an extra argument.

Note: In the proxy URL, we are passing username, password, IP address, and port. You will have to replace these with your Oxylabs’ sub-user’s credentials. If the IP address is public and doesn’t require any authentication, then we can omit the username and password and send the request as below:

```php
$client = new Client(); 
$client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://<proxy_address>:<port>']); 
```

## Rotating Proxies

It's also possible to use rotating proxies with Guzzle. We can do this in various ways. For example, if you have a list of IP addresses, you can simply create an array of IPs and rotate them manually using PHP programming. This can become tedious if you have to rotate a huge list of IPs.

Alternatively, you can take advantage of Oxylabs’ solutions, which automatically handle all the rotations and proxy management. In the next few sections, we will see how we can integrate Oxylabs' proxies with Guzzle. 

### Oxylab’s residential HTTP Proxy Setup

First, let’s set up Oxylabs' Residential HTTP proxy. Input “pr.oxylabs.io” in the HTTP proxy server and also set the port to “7777”. The code will look like this:

```php
$client = new Client();
echo($client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://username:password@pr.oxylabs.io:7777'])->getBody());
```

We are grabbing the Body of the response and printing it using `echo`. If everything works correctly, you should see an IP address and other location data in the terminal as soon as you execute the above code. 

### Oxylab’s Dedicated Datacenter HTTP Proxy Setup

If you want to set the Dedicated Datacenter Proxies instead, you will have to use the specific
data center IP address as the Server address. And, the port must be set to `60000`

```php
$client = new Client();
$r = $client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://username:password@192.168.2.100:60000'])
echo($r->getBody());
```

In the above code, we are using an example IP address `192.168.2.100`. You will have to
replace it with your Dedicated Datacenter IP address. Also, you will have to use your Oxylabs' credentials instead of username and password.

### Oxylabs Datacenter HTTP Proxy Setup

For the Datacenter Proxy, the server address will be `dc.oxylabs.io` and port
`8000`. So the code will look like this:

```php
$client = new Client();
$r = $client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://username:password@dc.oxylabs.io:8000'])
echo($r->getBody());
```

### Oxylab whiteListed IP proxy setup

In addition to the above methods, Oxylabs also supports whitelisting IP addresses  for specific services. Once you whitelist your IP from the Oxylabs dashboard, you can use proxies without sending credentials on each request. This not only simplifies the setup but also increases the security of your proxies since you don’t have to keep your credentials in your scripts anymore. 

For example, let’s say you have whitelisted your IP address for using the Oxylabs Residential Proxies. The code that we have written earlier can be simplified and written as below:

```php
$client = new Client();
echo($client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://pr.oxylabs.io:7777'])->getBody());
```

Oxylabs will automatically detect the IP address from your request and match it with the whitelisted IP and let your request pass through. The same technique can be used with Datacenter Proxies as well. Once whitelisted, you can omit the username and password for those two as well.

So for Dedicated Datacenter Proxies, the code will look like this:

```php
$client = new Client();
echo($client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://192.168.2.100:60000'])→getBody());
```

And, for Datacenter Proxies, it will be:

```php
$client = new Client(); 
$r = $client->request('GET', 'https://ip.oxylabs.io/location', ['proxy' => 'http://dc.oxylabs.io:8000']) 
echo($r->getBody());
```

## Conclusion

As you can see, setting up proxies in Guzzle is quite easy and worth all the benefits you get, such as no-hassle HTTP requests sending and more. To learn more about web scraping with PHP, check out [our PHP web scraping guide](https://oxylabs.io/blog/web-scraping-php?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| A proxy on one request | The `proxy` request option passed to a Guzzle client call |
| A proxy on every request | The same option set once in the `GuzzleHttp\Client` constructor |
| Residential Proxies | The residential entry point with credentials and country selection |
| Dedicated Datacenter Proxies | A dedicated IP from your proxy list, authenticated by username |
| Shared Datacenter Proxies | The shared datacenter endpoint for higher-volume, lower-cost work |
| IP whitelisting | The same setup without credentials, where the proxy authorises your IP |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I set a proxy for every Guzzle request?

Pass `proxy` inside the `GuzzleHttp\Client` constructor options rather than on the individual call. Every request made through that client inherits it, and a per-request `proxy` option still overrides it when you need an exception.

### Can HTTP and HTTPS use different proxies?

Yes. Give `proxy` an array keyed by `http` and `https`, and add a `no` key listing hosts that should be reached directly.

### What is the difference between username authentication and IP whitelisting?

With username authentication the credentials travel in the proxy URL, which works from any machine. With whitelisting you register your server's IP once and send no credentials — simpler on a fixed host, unusable from a changing one. Both are shown above.

### Why do my requests fail with a 407?

A 407 is the proxy rejecting your credentials. Check that the username and password are URL-encoded inside the proxy URI — a literal `@` or `:` in a password will otherwise be read as a delimiter.

### Do I need cURL installed for this to work?

Guzzle uses PHP's cURL extension when it is available and falls back to the PHP stream wrapper when it is not. Proxy support works either way, but cURL is the faster and better-tested path.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877)
- [Web scraping with PHP](https://oxylabs.io/blog/web-scraping-php?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877) — the wider PHP guide
- [Proxy integration guides](https://github.com/oxylabs/proxy-integrations) — the same setup in other tools and languages
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=guzzle-proxy&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
