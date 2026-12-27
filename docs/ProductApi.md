# \ProductApi

All URIs are relative to *https://api.api2cart.local.com/v1.1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**product_add**](ProductApi.md#product_add) | **POST** /product.add.json | product.add
[**product_add_batch**](ProductApi.md#product_add_batch) | **POST** /product.add.batch.json | product.add.batch
[**product_attribute_list**](ProductApi.md#product_attribute_list) | **GET** /product.attribute.list.json | product.attribute.list
[**product_attribute_value_set**](ProductApi.md#product_attribute_value_set) | **POST** /product.attribute.value.set.json | product.attribute.value.set
[**product_attribute_value_unset**](ProductApi.md#product_attribute_value_unset) | **POST** /product.attribute.value.unset.json | product.attribute.value.unset
[**product_brand_list**](ProductApi.md#product_brand_list) | **GET** /product.brand.list.json | product.brand.list
[**product_child_item_find**](ProductApi.md#product_child_item_find) | **GET** /product.child_item.find.json | product.child_item.find
[**product_child_item_info**](ProductApi.md#product_child_item_info) | **GET** /product.child_item.info.json | product.child_item.info
[**product_child_item_list**](ProductApi.md#product_child_item_list) | **GET** /product.child_item.list.json | product.child_item.list
[**product_count**](ProductApi.md#product_count) | **GET** /product.count.json | product.count
[**product_currency_add**](ProductApi.md#product_currency_add) | **POST** /product.currency.add.json | product.currency.add
[**product_currency_list**](ProductApi.md#product_currency_list) | **GET** /product.currency.list.json | product.currency.list
[**product_delete**](ProductApi.md#product_delete) | **DELETE** /product.delete.json | product.delete
[**product_delete_batch**](ProductApi.md#product_delete_batch) | **POST** /product.delete.batch.json | product.delete.batch
[**product_find**](ProductApi.md#product_find) | **GET** /product.find.json | product.find
[**product_image_add**](ProductApi.md#product_image_add) | **POST** /product.image.add.json | product.image.add
[**product_image_delete**](ProductApi.md#product_image_delete) | **DELETE** /product.image.delete.json | product.image.delete
[**product_image_update**](ProductApi.md#product_image_update) | **PUT** /product.image.update.json | product.image.update
[**product_info**](ProductApi.md#product_info) | **GET** /product.info.json | product.info
[**product_list**](ProductApi.md#product_list) | **GET** /product.list.json | product.list
[**product_manufacturer_add**](ProductApi.md#product_manufacturer_add) | **POST** /product.manufacturer.add.json | product.manufacturer.add
[**product_option_add**](ProductApi.md#product_option_add) | **POST** /product.option.add.json | product.option.add
[**product_option_assign**](ProductApi.md#product_option_assign) | **POST** /product.option.assign.json | product.option.assign
[**product_option_delete**](ProductApi.md#product_option_delete) | **DELETE** /product.option.delete.json | product.option.delete
[**product_option_list**](ProductApi.md#product_option_list) | **GET** /product.option.list.json | product.option.list
[**product_option_value_add**](ProductApi.md#product_option_value_add) | **POST** /product.option.value.add.json | product.option.value.add
[**product_option_value_assign**](ProductApi.md#product_option_value_assign) | **POST** /product.option.value.assign.json | product.option.value.assign
[**product_option_value_delete**](ProductApi.md#product_option_value_delete) | **DELETE** /product.option.value.delete.json | product.option.value.delete
[**product_option_value_update**](ProductApi.md#product_option_value_update) | **PUT** /product.option.value.update.json | product.option.value.update
[**product_price_add**](ProductApi.md#product_price_add) | **POST** /product.price.add.json | product.price.add
[**product_price_delete**](ProductApi.md#product_price_delete) | **DELETE** /product.price.delete.json | product.price.delete
[**product_price_update**](ProductApi.md#product_price_update) | **PUT** /product.price.update.json | product.price.update
[**product_review_list**](ProductApi.md#product_review_list) | **GET** /product.review.list.json | product.review.list
[**product_store_assign**](ProductApi.md#product_store_assign) | **POST** /product.store.assign.json | product.store.assign
[**product_tax_add**](ProductApi.md#product_tax_add) | **POST** /product.tax.add.json | product.tax.add
[**product_update**](ProductApi.md#product_update) | **PUT** /product.update.json | product.update
[**product_update_batch**](ProductApi.md#product_update_batch) | **POST** /product.update.batch.json | product.update.batch
[**product_variant_add**](ProductApi.md#product_variant_add) | **POST** /product.variant.add.json | product.variant.add
[**product_variant_add_batch**](ProductApi.md#product_variant_add_batch) | **POST** /product.variant.add.batch.json | product.variant.add.batch
[**product_variant_delete**](ProductApi.md#product_variant_delete) | **DELETE** /product.variant.delete.json | product.variant.delete
[**product_variant_delete_batch**](ProductApi.md#product_variant_delete_batch) | **POST** /product.variant.delete.batch.json | product.variant.delete.batch
[**product_variant_image_add**](ProductApi.md#product_variant_image_add) | **POST** /product.variant.image.add.json | product.variant.image.add
[**product_variant_image_delete**](ProductApi.md#product_variant_image_delete) | **DELETE** /product.variant.image.delete.json | product.variant.image.delete
[**product_variant_price_add**](ProductApi.md#product_variant_price_add) | **POST** /product.variant.price.add.json | product.variant.price.add
[**product_variant_price_delete**](ProductApi.md#product_variant_price_delete) | **DELETE** /product.variant.price.delete.json | product.variant.price.delete
[**product_variant_price_update**](ProductApi.md#product_variant_price_update) | **PUT** /product.variant.price.update.json | product.variant.price.update
[**product_variant_update**](ProductApi.md#product_variant_update) | **PUT** /product.variant.update.json | product.variant.update
[**product_variant_update_batch**](ProductApi.md#product_variant_update_batch) | **POST** /product.variant.update.batch.json | product.variant.update.batch



## product_add

> models::ProductAdd200Response product_add(product_add)
product.add

Add new product to store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_add** | [**ProductAdd**](ProductAdd.md) |  | [required] |

### Return type

[**models::ProductAdd200Response**](ProductAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_add_batch

> models::CategoryAddBatch200Response product_add_batch(product_add_batch)
product.add.batch

Add new products to the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_add_batch** | [**ProductAddBatch**](ProductAddBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_attribute_list

> models::ModelResponseProductAttributeList product_attribute_list(product_id, start, count, page_cursor, attribute_id, variant_id, attribute_group_id, lang_id, store_id, set_name, sort_by, sort_direction, response_fields, params, exclude)
product.attribute.list

Get list of attributes and values.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Retrieves attributes specified by product id | [required] |
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve entities via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**attribute_id** | Option<**String**> | Retrieves info for specified attribute_id |  |
**variant_id** | Option<**String**> | Defines product's variants specified by variant id |  |
**attribute_group_id** | Option<**String**> | Filter by attribute_group_id |  |
**lang_id** | Option<**String**> | Retrieves attributes specified by language id |  |
**store_id** | Option<**String**> | Retrieves attributes specified by store id |  |
**set_name** | Option<**String**> | Retrieves attributes specified by set_name in Magento |  |
**sort_by** | Option<**String**> | Set field to sort by |  |[default to attribute_id]
**sort_direction** | Option<**String**> | Set sorting direction |  |[default to asc]
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to attribute_id,name]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |

### Return type

[**models::ModelResponseProductAttributeList**](Model_Response_Product_Attribute_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_attribute_value_set

> models::ProductAttributeValueSet200Response product_attribute_value_set(product_id, attribute_id, attribute_group_id, attribute_name, value, value_id, lang_id, store_id, idempotency_key)
product.attribute.value.set

Set attribute value to product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the attribute should be added | [required] |
**attribute_id** | Option<**String**> | Filter by attribute_id |  |
**attribute_group_id** | Option<**String**> | Filter by attribute_group_id |  |
**attribute_name** | Option<**String**> | Define attribute name |  |
**value** | Option<**String**> | Define attribute value |  |
**value_id** | Option<**i32**> | Define attribute value id |  |
**lang_id** | Option<**String**> | Language id |  |
**store_id** | Option<**String**> | Store Id |  |
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductAttributeValueSet200Response**](ProductAttributeValueSet_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_attribute_value_unset

> models::ProductAttributeValueUnset200Response product_attribute_value_unset(product_id, attribute_id, store_id, include_default, reindex, clear_cache, idempotency_key)
product.attribute.value.unset

Removes attribute value for a product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Product id | [required] |
**attribute_id** | **String** | Attribute Id | [required] |
**store_id** | Option<**String**> | Store Id |  |
**include_default** | Option<**bool**> | Boolean, whether or not to unset default value of the attribute, if applicable |  |[default to false]
**reindex** | Option<**bool**> | Is reindex required |  |[default to true]
**clear_cache** | Option<**bool**> | Is cache clear required |  |[default to true]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductAttributeValueUnset200Response**](ProductAttributeValueUnset_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_brand_list

> models::ModelResponseProductBrandList product_brand_list(start, count, page_cursor, brand_ids, category_id, parent_id, store_id, lang_id, find_where, find_value, created_from, created_to, modified_from, modified_to, avail, response_fields, params, exclude)
product.brand.list

Get list of brands from your store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve entities via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**brand_ids** | Option<**String**> | Retrieves brands specified by brand ids |  |
**category_id** | Option<**String**> | Retrieves product brands specified by category id |  |
**parent_id** | Option<**String**> | Retrieves brands specified by parent id |  |
**store_id** | Option<**String**> | Store Id |  |
**lang_id** | Option<**String**> | Language id |  |
**find_where** | Option<**String**> | Entity search that is specified by the comma-separated unique fields |  |
**find_value** | Option<**String**> | Entity search that is specified by some value |  |
**created_from** | Option<**String**> | Retrieve entities from their creation date |  |
**created_to** | Option<**String**> | Retrieve entities to their creation date |  |
**modified_from** | Option<**String**> | Retrieve entities from their modification date |  |
**modified_to** | Option<**String**> | Retrieve entities to their modification date |  |
**avail** | Option<**bool**> | Defines category's visibility status |  |[default to true]
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to id,name,short_description,active,url]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |

### Return type

[**models::ModelResponseProductBrandList**](Model_Response_Product_Brand_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_child_item_find

> models::ModelResponseProductChildItemFind product_child_item_find(find_value, find_where, find_params, store_id)
product.child_item.find

Search product child item (bundled item or configurable product variant) in store catalog.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**find_value** | Option<**String**> | Entity search that is specified by some value |  |
**find_where** | Option<**String**> | Entity search that is specified by the comma-separated unique fields |  |
**find_params** | Option<**String**> | Entity search that is specified by comma-separated parameters |  |[default to whole_words]
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::ModelResponseProductChildItemFind**](Model_Response_Product_ChildItem_Find.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_child_item_info

> models::ProductChildItemInfo200Response product_child_item_info(product_id, id, store_id, lang_id, currency_id, response_fields, params, exclude, use_latest_api_version)
product.child_item.info

Get child for specific product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Filter by parent product id | [required] |
**id** | **String** | Entity id | [required] |
**store_id** | Option<**String**> | Store Id |  |
**lang_id** | Option<**String**> | Language id |  |
**currency_id** | Option<**String**> | Currency Id |  |
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to force_all]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |
**use_latest_api_version** | Option<**bool**> | Use the latest platform API version |  |[default to false]

### Return type

[**models::ProductChildItemInfo200Response**](ProductChildItemInfo_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_child_item_list

> models::ModelResponseProductChildItemList product_child_item_list(start, count, page_cursor, product_id, product_ids, sku, store_id, lang_id, currency_id, avail_sale, find_value, find_where, created_from, created_to, modified_from, modified_to, group_ids, return_global, response_fields, params, exclude, report_request_id, disable_report_cache, use_latest_api_version)
product.child_item.list

Get a list of a product's child items, such as variants or bundle components. The total_count field in the response indicates the total number of items in the context of the current filter.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve products child items via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**product_id** | Option<**String**> | Filter by parent product id |  |
**product_ids** | Option<**String**> | Filter by parent product ids |  |
**sku** | Option<**String**> | Filter by products variant's sku |  |
**store_id** | Option<**String**> | Store Id |  |
**lang_id** | Option<**String**> | Language id |  |
**currency_id** | Option<**String**> | Currency Id |  |
**avail_sale** | Option<**bool**> | Specifies the set of available/not available products for sale |  |
**find_value** | Option<**String**> | Entity search that is specified by some value |  |
**find_where** | Option<**String**> | Child products search that is specified by field |  |
**created_from** | Option<**String**> | Retrieve entities from their creation date |  |
**created_to** | Option<**String**> | Retrieve entities to their creation date |  |
**modified_from** | Option<**String**> | Retrieve entities from their modification date |  |
**modified_to** | Option<**String**> | Retrieve entities to their modification date |  |
**group_ids** | Option<**String**> | Retrieves the prices of price lists in advanced_price only for the customer groups specified by their ids; 0 stands for the price lists assigned to no group. Filters only the items of advanced_price, not the child items themselves |  |
**return_global** | Option<**bool**> | Determines the type of products to be returned. If set to 'true', only global products will be returned; if set to 'false', only local products will be returned. |  |[default to false]
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to force_all]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |
**report_request_id** | Option<**String**> | Report request id |  |
**disable_report_cache** | Option<**bool**> | Disable report cache for current request |  |[default to false]
**use_latest_api_version** | Option<**bool**> | Use the latest platform API version |  |[default to false]

### Return type

[**models::ModelResponseProductChildItemList**](Model_Response_Product_ChildItem_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_count

> models::ModelResponseProductCount product_count(sku, product_ids, since_id, categories_ids, category_id, store_id, vendor_id, lang_id, avail_view, avail_sale, is_partial_or_full_out_of_stock, created_from, created_to, modified_from, modified_to, brand_name, manufacturer_id, product_attributes, status, r#type, visible, find_value, find_where, report_request_id, return_global, disable_report_cache, use_latest_api_version)
product.count

Count products in store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sku** | Option<**String**> | Filter by product's sku |  |
**product_ids** | Option<**String**> | Counts products specified by product ids |  |
**since_id** | Option<**String**> | Retrieve entities starting from the specified id. |  |
**categories_ids** | Option<**String**> | Defines product add that is specified by comma-separated categories id |  |
**category_id** | Option<**String**> | Counts products specified by category id |  |
**store_id** | Option<**String**> | Counts products specified by store id |  |
**vendor_id** | Option<**String**> | Counts products specified by vendor id |  |
**lang_id** | Option<**String**> | Counts products specified by language id |  |
**avail_view** | Option<**bool**> | Specifies the set of visible/invisible products |  |
**avail_sale** | Option<**bool**> | Specifies the set of available/not available products for sale.<br/>On BigCommerce the count checks only whether the product is set as purchasable and ignores stock (pre-order products are counted neither as true nor as false), so it can differ from product.list with the same value, which also checks stock at all inventory locations |  |
**is_partial_or_full_out_of_stock** | Option<**bool**> | Specifies the set of products that are out of stock completely or partially. Only true is supported: it returns products tracked per product that have no stock, and products tracked per variant that have at least one out-of-stock variant, even while other variants of the same product still have stock. Stock is checked at the default inventory location only, so a product that still has stock at another location can be returned, and a product whose only variant is the base one is not matched. Unlike avail_sale, which answers for the product as a whole, this catches a product that still sells overall because some of its variants do |  |
**created_from** | Option<**String**> | Retrieve entities from their creation date |  |
**created_to** | Option<**String**> | Retrieve entities to their creation date |  |
**modified_from** | Option<**String**> | Retrieve entities from their modification date |  |
**modified_to** | Option<**String**> | Retrieve entities to their modification date |  |
**brand_name** | Option<**String**> | Retrieves brands specified by brand name |  |
**manufacturer_id** | Option<**String**> | Defines product's manufacturer by manufacturer_id |  |
**product_attributes** | Option<[**Vec<String>**](String.md)> | Defines product attributes |  |
**status** | Option<**String**> | Defines product's status |  |
**r#type** | Option<**String**> | Defines products's type |  |
**visible** | Option<**String**> | Filter items by visibility status |  |[default to everywhere]
**find_value** | Option<**String**> | Entity search that is specified by some value |  |
**find_where** | Option<**String**> | Counts products that are searched specified by field |  |
**report_request_id** | Option<**String**> | Report request id |  |
**return_global** | Option<**bool**> | Determines the type of products to be returned. If set to 'true', only global products will be returned; if set to 'false', only local products will be returned. |  |[default to false]
**disable_report_cache** | Option<**bool**> | Disable report cache for current request |  |[default to false]
**use_latest_api_version** | Option<**bool**> | Use the latest platform API version |  |[default to false]

### Return type

[**models::ModelResponseProductCount**](Model_Response_Product_Count.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_currency_add

> models::ProductCurrencyAdd200Response product_currency_add(iso3, rate, name, avail, symbol_left, symbol_right, default, idempotency_key)
product.currency.add

Add currency and/or set default in store

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**iso3** | **String** | Specifies standardized currency code | [required] |
**rate** | **f64** | Defines the numerical identifier against to the major currency | [required] |
**name** | Option<**String**> | Defines currency's name |  |
**avail** | Option<**bool**> | Specifies whether the currency is available |  |[default to true]
**symbol_left** | Option<**String**> | Defines the symbol that is located before the currency |  |
**symbol_right** | Option<**String**> | Defines the symbol that is located after the currency |  |
**default** | Option<**bool**> | Specifies currency's default meaning |  |[default to false]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductCurrencyAdd200Response**](ProductCurrencyAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_currency_list

> models::ModelResponseProductCurrencyList product_currency_list(start, count, page_cursor, default, avail, response_fields, params, exclude)
product.currency.list

Get list of currencies

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve entities via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**default** | Option<**bool**> | Specifies the set of default/not default currencies |  |
**avail** | Option<**bool**> | Specifies the set of available/not available currencies |  |
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to name,iso3,default,avail]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |

### Return type

[**models::ModelResponseProductCurrencyList**](Model_Response_Product_Currency_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_delete

> models::CustomerDelete200Response product_delete(id, store_id)
product.delete

Product delete

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Product id that will be removed | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::CustomerDelete200Response**](CustomerDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_delete_batch

> models::CategoryAddBatch200Response product_delete_batch(product_delete_batch)
product.delete.batch

Remove product from the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_delete_batch** | [**ProductDeleteBatch**](ProductDeleteBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_find

> models::ModelResponseProductFind product_find(find_value, find_where, find_params, find_what, lang_id, store_id)
product.find

Search product in store catalog. \"Apple\" is specified here by default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**find_value** | **String** | Entity search that is specified by some value | [required] |
**find_where** | Option<**String**> | Entity search that is specified by the comma-separated unique fields |  |[default to name]
**find_params** | Option<**String**> | Entity search that is specified by comma-separated parameters |  |[default to whole_words]
**find_what** | Option<**String**> | Parameter's value specifies the entity that has to be found |  |[default to product]
**lang_id** | Option<**String**> | Search products specified by language id |  |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::ModelResponseProductFind**](Model_Response_Product_Find.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_image_add

> models::ProductImageAdd200Response product_image_add(product_image_add)
product.image.add

Add image to product

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_image_add** | [**ProductImageAdd**](ProductImageAdd.md) |  | [required] |

### Return type

[**models::ProductImageAdd200Response**](ProductImageAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_image_delete

> models::AttributeDelete200Response product_image_delete(product_id, id, store_id)
product.image.delete

Delete image

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the image should be deleted | [required] |
**id** | **String** | Entity id | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_image_update

> models::ProductImageUpdate200Response product_image_update(product_id, id, variant_ids, store_id, lang_id, image_name, r#type, label, position, hidden, idempotency_key)
product.image.update

Update details of image

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the image should be updated | [required] |
**id** | **String** | Defines image update specified by image id | [required] |
**variant_ids** | Option<**String**> | Defines product's variants ids |  |
**store_id** | Option<**String**> | Store Id |  |
**lang_id** | Option<**String**> | Language id |  |
**image_name** | Option<**String**> | Defines image's name |  |
**r#type** | Option<**String**> | Defines image's types that are specified by comma-separated list |  |[default to additional]
**label** | Option<**String**> | Defines alternative text that has to be attached to the picture |  |
**position** | Option<**i32**> | Defines image’s position in the list |  |
**hidden** | Option<**bool**> | Define is hide image |  |
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductImageUpdate200Response**](ProductImageUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_info

> models::ProductInfo200Response product_info(id, store_id, vendor_id, lang_id, currency_id, response_fields, params, exclude, report_request_id, disable_report_cache, use_latest_api_version)
product.info

Get information about a specific product by its ID. In the case of a multistore configuration, use the store_id filter to get a response in the context of a specific store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Retrieves product's info specified by product id | [required] |
**store_id** | Option<**String**> | Retrieves product info specified by store id |  |
**vendor_id** | Option<**String**> | Vendor Id |  |
**lang_id** | Option<**String**> | Retrieves product info specified by language id |  |
**currency_id** | Option<**String**> | Currency Id |  |
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to id,name,description,price,categories_ids]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |
**report_request_id** | Option<**String**> | Report request id |  |
**disable_report_cache** | Option<**bool**> | Disable report cache for current request |  |[default to false]
**use_latest_api_version** | Option<**bool**> | Use the latest platform API version |  |[default to false]

### Return type

[**models::ProductInfo200Response**](ProductInfo_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_list

> models::ModelResponseProductList product_list(start, count, page_cursor, product_ids, since_id, categories_ids, category_id, store_id, vendor_id, lang_id, currency_id, avail_view, avail_sale, is_partial_or_full_out_of_stock, created_from, created_to, modified_from, modified_to, sku, brand_name, product_attributes, manufacturer_id, status, r#type, visible, find_value, find_where, return_global, params, response_fields, exclude, sort_by, sort_direction, report_request_id, disable_cache, disable_report_cache, use_latest_api_version, product_type)
product.list

Get list of products from your store. Returns 10 products by default.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve products via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**product_ids** | Option<**String**> | Retrieves products specified by product ids |  |
**since_id** | Option<**String**> | Retrieve entities starting from the specified id. |  |
**categories_ids** | Option<**String**> | Retrieves products specified by categories ids |  |
**category_id** | Option<**String**> | Retrieves products specified by category id |  |
**store_id** | Option<**String**> | Retrieves products specified by store id |  |
**vendor_id** | Option<**String**> | Retrieves products specified by vendor id |  |
**lang_id** | Option<**String**> | Retrieves products specified by language id |  |
**currency_id** | Option<**String**> | Currency Id |  |
**avail_view** | Option<**bool**> | Specifies the set of visible/invisible products |  |
**avail_sale** | Option<**bool**> | Specifies the set of available/not available products for sale |  |
**is_partial_or_full_out_of_stock** | Option<**bool**> | Specifies the set of products that are out of stock completely or partially. Only true is supported: it returns products tracked per product that have no stock, and products tracked per variant that have at least one out-of-stock variant, even while other variants of the same product still have stock. Stock is checked at the default inventory location only, so a product that still has stock at another location can be returned, and a product whose only variant is the base one is not matched. Unlike avail_sale, which answers for the product as a whole, this catches a product that still sells overall because some of its variants do |  |
**created_from** | Option<**String**> | Retrieve entities from their creation date |  |
**created_to** | Option<**String**> | Retrieve entities to their creation date |  |
**modified_from** | Option<**String**> | Retrieve entities from their modification date |  |
**modified_to** | Option<**String**> | Retrieve entities to their modification date |  |
**sku** | Option<**String**> | Filter by product's sku |  |
**brand_name** | Option<**String**> | Retrieves brands specified by brand name |  |
**product_attributes** | Option<[**Vec<String>**](String.md)> | Defines product attributes |  |
**manufacturer_id** | Option<**String**> | Defines product's manufacturer by manufacturer_id |  |
**status** | Option<**String**> | Defines product's status |  |
**r#type** | Option<**String**> | Defines products's type |  |
**visible** | Option<**String**> | Filter items by visibility status |  |[default to everywhere]
**find_value** | Option<**String**> | Entity search that is specified by some value |  |
**find_where** | Option<**String**> | Product search that is specified by field |  |
**return_global** | Option<**bool**> | Determines the type of products to be returned. If set to 'true', only global products will be returned; if set to 'false', only local products will be returned. |  |[default to false]
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to id,name,description,price,categories_ids]
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |
**sort_by** | Option<**String**> | Set field to sort by |  |[default to id]
**sort_direction** | Option<**String**> | Set sorting direction |  |[default to asc]
**report_request_id** | Option<**String**> | Report request id |  |
**disable_cache** | Option<**bool**> | Disable cache for current request |  |[default to false]
**disable_report_cache** | Option<**bool**> | Disable report cache for current request |  |[default to false]
**use_latest_api_version** | Option<**bool**> | Use the latest platform API version |  |[default to false]
**product_type** | Option<**String**> | A categorization for the product |  |

### Return type

[**models::ModelResponseProductList**](Model_Response_Product_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_manufacturer_add

> models::ProductManufacturerAdd200Response product_manufacturer_add(product_id, manufacturer, store_id, description, meta_title, meta_keywords, meta_description, search_keywords, image_url, seo_url, idempotency_key)
product.manufacturer.add

Add manufacturer to store and assign to product

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines products specified by product id | [required] |
**manufacturer** | **String** | Defines product’s manufacturer's name | [required] |
**store_id** | Option<**String**> | Store Id |  |
**description** | Option<**String**> | Defines manufacturer's description |  |
**meta_title** | Option<**String**> | Defines unique meta title for each entity |  |
**meta_keywords** | Option<**String**> | Defines unique meta keywords for each entity |  |
**meta_description** | Option<**String**> | Defines unique meta description of a entity |  |
**search_keywords** | Option<**String**> | Defines unique search keywords |  |
**image_url** | Option<**String**> | Image Url |  |
**seo_url** | Option<**String**> | Defines unique URL for SEO |  |
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductManufacturerAdd200Response**](ProductManufacturerAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_add

> models::ProductOptionAdd200Response product_option_add(product_option_add)
product.option.add

Add product option from store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_option_add** | [**ProductOptionAdd**](ProductOptionAdd.md) |  | [required] |

### Return type

[**models::ProductOptionAdd200Response**](ProductOptionAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_assign

> models::ProductOptionAssign200Response product_option_assign(product_id, option_id, required, sort_order, option_values, clear_cache, idempotency_key)
product.option.assign

Assign option from product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the option should be assigned | [required] |
**option_id** | **String** | Defines option id which has to be assigned | [required] |
**required** | Option<**bool**> | Defines if the option is required |  |[default to false]
**sort_order** | Option<**i32**> | Sort number in the list |  |[default to 0]
**option_values** | Option<**String**> | Defines option values that has to be assigned |  |
**clear_cache** | Option<**bool**> | Is cache clear required |  |[default to true]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductOptionAssign200Response**](ProductOptionAssign_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_delete

> models::AttributeDelete200Response product_option_delete(option_id, product_id, store_id)
product.option.delete

Product option delete.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**option_id** | **String** | Defines option id that should be deleted | [required] |
**product_id** | **String** | Defines product id where the option should be deleted | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_list

> models::ModelResponseProductOptionList product_option_list(start, count, product_id, lang_id, store_id, response_fields, params, exclude)
product.option.list

Get list of options.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**product_id** | Option<**String**> | Retrieves products' options specified by product id |  |
**lang_id** | Option<**String**> | Language id |  |
**store_id** | Option<**String**> | Store Id |  |
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to id,name,description]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |

### Return type

[**models::ModelResponseProductOptionList**](Model_Response_Product_Option_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_value_add

> models::ProductOptionValueAdd200Response product_option_value_add(product_id, option_id, option_value, sort_order, display_value, is_default, clear_cache, idempotency_key)
product.option.value.add

Add product option item from option.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the option value should be added | [required] |
**option_id** | **String** | Defines option id where the value has to be added | [required] |
**option_value** | Option<**String**> | Defines option value that has to be added |  |
**sort_order** | Option<**i32**> | Sort number in the list |  |[default to 0]
**display_value** | Option<**String**> | Defines the value that will be displayed for the option value |  |
**is_default** | Option<**bool**> | Defines as a default |  |
**clear_cache** | Option<**bool**> | Is cache clear required |  |[default to true]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductOptionValueAdd200Response**](ProductOptionValueAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_value_assign

> models::ProductOptionValueAssign200Response product_option_value_assign(product_option_id, option_value_id, clear_cache, idempotency_key)
product.option.value.assign

Assign product option item from product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_option_id** | **i32** | Defines product's option id where the value has to be assigned | [required] |
**option_value_id** | **String** | Defines value id that has to be assigned | [required] |
**clear_cache** | Option<**bool**> | Is cache clear required |  |[default to true]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::ProductOptionValueAssign200Response**](ProductOptionValueAssign_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_value_delete

> models::AttributeDelete200Response product_option_value_delete(option_id, option_value_id, product_id, store_id)
product.option.value.delete

Product option value delete.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**option_id** | **String** | Defines option id where the value should be deleted | [required] |
**option_value_id** | **String** | Defines option value id that should be deleted | [required] |
**product_id** | **String** | Defines product id where the option value should be deleted | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_option_value_update

> models::AccountConfigUpdate200Response product_option_value_update(product_id, option_id, option_value_id, option_value, price, quantity, display_value, clear_cache, idempotency_key)
product.option.value.update

Update product option item from option.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the option value should be updated | [required] |
**option_id** | **String** | Defines option id where the value has to be updated | [required] |
**option_value_id** | **String** | Defines value id that has to be assigned | [required] |
**option_value** | Option<**String**> | Defines option value that has to be added |  |
**price** | Option<**f64**> | Defines new product option price |  |
**quantity** | Option<**f64**> | Defines new products' options quantity |  |
**display_value** | Option<**String**> | Defines the value that will be displayed for the option value |  |
**clear_cache** | Option<**bool**> | Is cache clear required |  |[default to true]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_price_add

> models::CartValidate200Response product_price_add(product_price_add)
product.price.add

Add some prices to the product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_price_add** | [**ProductPriceAdd**](ProductPriceAdd.md) |  | [required] |

### Return type

[**models::CartValidate200Response**](CartValidate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_price_delete

> models::AttributeDelete200Response product_price_delete(product_id, group_prices, store_id)
product.price.delete

Delete some prices of the product

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines the product where the price has to be deleted | [required] |
**group_prices** | Option<**String**> | Defines product's group prices |  |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_price_update

> models::AccountConfigUpdate200Response product_price_update(product_price_update)
product.price.update

Update some prices of the product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_price_update** | [**ProductPriceUpdate**](ProductPriceUpdate.md) |  | [required] |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_review_list

> models::ModelResponseProductReviewList product_review_list(product_id, start, count, page_cursor, ids, store_id, lang_id, status, created_from, created_to, customer_id, sort_by, sort_direction, response_fields, params, exclude)
product.review.list

Get reviews of a specific product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Product id | [required] |
**start** | Option<**i32**> | This parameter sets the number from which you want to get entities |  |[default to 0]
**count** | Option<**i32**> | This parameter sets the entity amount that has to be retrieved. Max allowed count=250 |  |[default to 10]
**page_cursor** | Option<**String**> | Used to retrieve entities via cursor-based pagination (it can't be used with any other filtering parameter) |  |
**ids** | Option<**String**> | Retrieves reviews specified by ids |  |
**store_id** | Option<**String**> | Store Id |  |
**lang_id** | Option<**String**> | Language id |  |
**status** | Option<**String**> | Defines status |  |
**created_from** | Option<**String**> | Retrieve entities from their creation date |  |
**created_to** | Option<**String**> | Retrieve entities to their creation date |  |
**customer_id** | Option<**String**> | Retrieves orders specified by customer id |  |
**sort_by** | Option<**String**> | Set field to sort by |  |[default to id]
**sort_direction** | Option<**String**> | Set sorting direction |  |[default to asc]
**response_fields** | Option<**String**> | Set this parameter to choose which entity fields to retrieve. Use comma-separated field names in curly braces, nested to match the response structure, e.g. {result{product{id,name}}}. The wildcard * returns every field at a level: {*} gives the whole response, {result{product{*}}} all product fields. |  |
**params** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to retrieve |  |[default to id,customer_id,email,message,status,product_id,nick_name,summary,rating,ratings,status,created_time]
**exclude** | Option<**String**> | Important! Parameter deprecated, use response_fields instead. Set this parameter in order to choose which entity fields you want to ignore. Works only if parameter `params` equal force_all |  |

### Return type

[**models::ModelResponseProductReviewList**](Model_Response_Product_Review_List.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_store_assign

> models::AccountConfigUpdate200Response product_store_assign(product_id, store_id, idempotency_key)
product.store.assign

Assign product to store

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines id of the product which should be assigned to a store | [required] |
**store_id** | **String** | Defines id of the store product should be assigned to | [required] |
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> |  |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_tax_add

> models::ProductTaxAdd200Response product_tax_add(product_tax_add)
product.tax.add

Add tax class and tax rate to store and assign to product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_tax_add** | [**ProductTaxAdd**](ProductTaxAdd.md) |  | [required] |

### Return type

[**models::ProductTaxAdd200Response**](ProductTaxAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_update

> models::AccountConfigUpdate200Response product_update(product_update)
product.update

This method can be used to update certain product data. The list of supported parameters depends on the specific platform. Please transmit only those parameters that are supported by the particular platform. Please note that to update the product quantity, it is recommended to use relative parameters (increase_quantity or reduce_quantity) to avoid unexpected overwrites on heavily loaded stores.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_update** | [**ProductUpdate**](ProductUpdate.md) |  | [required] |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_update_batch

> models::CategoryAddBatch200Response product_update_batch(product_update_batch)
product.update.batch

Update products on the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_update_batch** | [**ProductUpdateBatch**](ProductUpdateBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_add

> models::ProductVariantAdd200Response product_variant_add(product_variant_add)
product.variant.add

Add variant to product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_add** | [**ProductVariantAdd**](ProductVariantAdd.md) |  | [required] |

### Return type

[**models::ProductVariantAdd200Response**](ProductVariantAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_add_batch

> models::CategoryAddBatch200Response product_variant_add_batch(product_variant_add_batch)
product.variant.add.batch

Add new product variants to the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_add_batch** | [**ProductVariantAddBatch**](ProductVariantAddBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_delete

> models::AttributeValueDelete200Response product_variant_delete(id, product_id, store_id)
product.variant.delete

Delete variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Defines variant removal, specified by variant id | [required] |
**product_id** | **String** | Defines product's id where the variant has to be deleted | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeValueDelete200Response**](AttributeValueDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_delete_batch

> models::CategoryAddBatch200Response product_variant_delete_batch(product_variant_delete_batch)
product.variant.delete.batch

Remove product variants from the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_delete_batch** | [**ProductVariantDeleteBatch**](ProductVariantDeleteBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_image_add

> models::ProductVariantImageAdd200Response product_variant_image_add(product_variant_image_add)
product.variant.image.add

Add image to product

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_image_add** | [**ProductVariantImageAdd**](ProductVariantImageAdd.md) |  | [required] |

### Return type

[**models::ProductVariantImageAdd200Response**](ProductVariantImageAdd_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_image_delete

> models::AttributeDelete200Response product_variant_image_delete(product_id, product_variant_id, id, store_id)
product.variant.image.delete

Delete  image to product

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** | Defines product id where the variant image should be deleted | [required] |
**product_variant_id** | **String** | Defines product's variants specified by variant id | [required] |
**id** | **String** | Entity id | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_price_add

> models::CartValidate200Response product_variant_price_add(product_variant_price_add)
product.variant.price.add

Add some prices to the product variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_price_add** | [**ProductVariantPriceAdd**](ProductVariantPriceAdd.md) |  | [required] |

### Return type

[**models::CartValidate200Response**](CartValidate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_price_delete

> models::AttributeDelete200Response product_variant_price_delete(id, product_id, group_prices, store_id)
product.variant.price.delete

Delete some prices of the product variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Defines the variant where the price has to be deleted | [required] |
**product_id** | **String** | Product id | [required] |
**group_prices** | **String** | Defines variants's group prices | [required] |
**store_id** | Option<**String**> | Store Id |  |

### Return type

[**models::AttributeDelete200Response**](AttributeDelete_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_price_update

> models::AccountConfigUpdate200Response product_variant_price_update(product_variant_price_update)
product.variant.price.update

Update some prices of the product variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_price_update** | [**ProductVariantPriceUpdate**](ProductVariantPriceUpdate.md) |  | [required] |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_update

> models::AccountConfigUpdate200Response product_variant_update(product_variant_update)
product.variant.update

Update variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_update** | [**ProductVariantUpdate**](ProductVariantUpdate.md) |  | [required] |

### Return type

[**models::AccountConfigUpdate200Response**](AccountConfigUpdate_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## product_variant_update_batch

> models::CategoryAddBatch200Response product_variant_update_batch(product_variant_update_batch)
product.variant.update.batch

Update products variants on the store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_variant_update_batch** | [**ProductVariantUpdateBatch**](ProductVariantUpdateBatch.md) |  | [required] |

### Return type

[**models::CategoryAddBatch200Response**](CategoryAddBatch_200_response.md)

### Authorization

[StoreKeyAuth](../README.md#StoreKeyAuth), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

