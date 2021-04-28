## Page/Post by Slug

> * get array of page/post

Example Usage : 
```php
/**
 * @param    string  $slug        slug of page/post type
 * @param    string  $lang_slug   language for page/post type
 * @param    string  $id          GET page/post type by mongo ObjectId e.g "507f191e810c19729de860ea"
 * @param    string  $type        type for getting page OR post
 * @return    array               Data
 */

use optima\models\Cms;

$page_data = pageBySlug($slug, $lang_slug = 'EN', $id = null, $type = 'page')

```
Example Output:

```phparray
Array
(
    [featured_image] => 
    [featured_image_200] => 
    [content] => 
    [title] => Home
    [slug] => home
    [slug_all] => Array
        (
            [EN] => home
            [ES] => home
            [NL] => home
            [DE] => home
        )

    [meta_title] => Experienced real estate agency in Ibiza
    [meta_desc] => Buying or selling a property in Ibiza? Ibiza Estates is an experienced real estate agency in Ibiza. Take a look at our luxury properties, villas and houses for sale in Ibiza.
    [meta_keywords] => ibiza estates, ibiza estate real estate agency, ibiza real estate agency, real estate ibiza, best real estate agency ibiza, ibiza real estate, exclusive ibiza properties, luxury villas ibiza, luxury apartments ibiza, luxury villa ibiza, luxury apartment ibiza, luxury property in ibiza, luxury home in ibiza
    [custom_settings] => Array
        (
            [EN] => Array
                (
                    [0] => Array
                        (
                            [key] => bg_img5
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img.jpg
                        )

                    [1] => Array
                        (
                            [key] => bg_img4
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img1.jpg
                        )

                    [2] => Array
                        (
                            [key] => bg_img3
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img2.jpg
                        )

                    [3] => Array
                        (
                            [key] => bg_img2
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112336000000_img3.jpg
                        )

                    [4] => Array
                        (
                            [key] => bg_img1
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112337000000_img4.jpg
                        )

                )

            [NL] => Array
                (
                    [0] => Array
                        (
                            [key] => bg_img5
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img.jpg
                        )

                    [1] => Array
                        (
                            [key] => bg_img4
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img1.jpg
                        )

                    [2] => Array
                        (
                            [key] => bg_img3
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img2.jpg
                        )

                    [3] => Array
                        (
                            [key] => bg_img2
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112336000000_img3.jpg
                        )

                    [4] => Array
                        (
                            [key] => bg_img1
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112337000000_img4.jpg
                        )

                )

            [DE] => Array
                (
                    [0] => Array
                        (
                            [key] => bg_img5
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img.jpg
                        )

                    [1] => Array
                        (
                            [key] => bg_img4
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img1.jpg
                        )

                    [2] => Array
                        (
                            [key] => bg_img3
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112335000000_img2.jpg
                        )

                    [3] => Array
                        (
                            [key] => bg_img2
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112336000000_img3.jpg
                        )

                    [4] => Array
                        (
                            [key] => bg_img1
                            [value] => https://images.optima-crm.com/cms_medias/112/20191115112337000000_img4.jpg
                        )

                )

        )

    [created_at] => 2019-10-17T12:15:55+02:00
)
```