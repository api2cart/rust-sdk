# CartProxyCall

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**http_method** | **String** | HTTP method of the request to the platform. | 
**path** | **String** | Path of the resource, relative to the root of the API of the platform. The store address and the credentials of the connection are added by API2Cart. | 
**query** | Option<[**Vec<models::CartProxyCallQueryInner>**](CartProxyCall_query_inner.md)> | Query string parameters of the request to the platform, in the order they are sent. API2Cart encodes the names and the values; the query string they make may be up to 8000 bytes. | [optional]
**body** | Option<**String**> | Body of the request to the platform, as a string. | [optional]
**platform_api_version** | Option<**String**> | Version of the API of the platform the request is sent to. By default, the version the integration works with. | [optional]
**idempotency_key** | Option<**String**> | A unique identifier associated with a specific request. Repeated requests with the same <strong>idempotency_key</strong> return a cached response without re-executing the business logic. <strong>Please note that the cache lifetime is 15 minutes.</strong> | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


