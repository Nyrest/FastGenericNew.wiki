## **FastNew_MaxParameterCount**
> Type:    **Int32**  
> Default: `16`

Indicates the maximum number of parameters supported by `FastNew.CreateInstance`  

## **FastNew_PublicFastNewCore**
> Type:    **Boolean**  
> Default: `false`

Indicates whether internal classes `FastNew<...>` should be marked as public or internal

## **FastNew_GenerateCreateInstance**
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.CreateInstance` should be generated

## **FastNew_GenerateTryCreateInstance**
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.TryCreateInstance` should be generated

## **FastNew_GenerateTypeCreateInstance**
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.GetCreateInstance` should be generated

## **FastNew_NonPublicConstructorSupport**
> Type:    **Boolean**  
> Default: `true`

Indicates whether `CreateInstance` can use the non-public constructors.  
This also affects trimmable related attributes.

## **FastNew_Namespace**
> Type:    **String**  
> Default: `FastGenericNew`

Specifies the namespace of the generated code.  
Could be set to `%EMPTY%` to use global namespace (No namespace)

----
TODO