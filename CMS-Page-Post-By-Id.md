# Page/Post by Id

> * get array of page/post

Example Usage : 
```php
/**
 * @param    string  $id          Get page/post by mongo Object Id e.g "507f191e810c19729de860ea"
 *
 *
 * @return    array               Data
 */

use optima\models\Cms;

$page_data = Cms::postById($id);

```
Example Output:

```phparray
Array
(
    [featured_image] => 
    [featured_image_200] => 
    [content] => San Antonio Een huis kopen in San Antonio ofwel San Antonio de Portmany heeft veel voordelen. Deze kant van Ibiza wordt ook wel de sunset coast genoemd. Wanneer u naar woningen te koop in San Antonio zoekt, bent u verzekerd van een schitterende zonsondergang. Naast dit feit vindt u in de tweede stad van Ibiza veel voorzieningen. Wanneer u een huis in San Antonio gevonden heeft, hoeft u slechts tien minuten te rijden voor de mooiste én meest bekende stranden van Ibiza. Cala Conta en Cala Bassa bereikt u zo vanuit San Antonio. Ook de verbinding met Ibiza-stad is gunstig te noemen. San Antonio en Ibiza-stad worden met elkaar verbonden door de enige snelweg die het eiland telt.   


    [title] => San Antonio
    [slug] => huis-kopen-san-antonio
    [slug_all] => Array
        (
            [EN] => san-antonio-property-for-sale
            [NL] => huis-kopen-san-antonio
            [DE] => haus-kaufen-san-antonio
        )

    [meta_title] => Huis kopen op Ibiza in San Antonio
    [meta_desc] => Huis kopen Ibiza, deze woningen staan te koop in de regio San Antonio. Bekijk het aanbod van villa's, appartementen en huizen te koop in San Antonio, Ibiza.
    [meta_keywords] => onroerend goed kopen in san antonio, onroerend goed kopen san antonio, kopen van een huis san antonio, kopen van huis san antonio, onroerend goed te koop san antonio
    [custom_settings] => Array
        (
            [EN] => Array
                (
                    [0] => Array
                        (
                            [key] => lg_by_key
                            [value] => 578
                        )

                )

            [NL] => Array
                (
                    [0] => Array
                        (
                            [key] => lg_by_key
                            [value] => 578
                        )

                )

            [DE] => Array
                (
                    [0] => Array
                        (
                            [key] => lg_by_key
                            [value] => 578
                        )

                )

        )

    [created_at] => 2019-11-22T06:03:01+01:00
)
```