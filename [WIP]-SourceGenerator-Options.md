## **MaxParameterCount**
```csproj
<FastNew_MaxParameterCount>16</FastNew_MaxParameterCount>
```  
> Type:    **Int32**  
> Default: `16`

Indicates the maximum number of parameters supported by `FastNew.CreateInstance`  

## **PublicFastNewCore**
```csproj
<FastNew_PublicFastNewCore>false</FastNew_PublicFastNewCore>
```  
> Type:    **Boolean**  
> Default: `false`

Indicates whether internal classes `FastNew<...>` should be marked as public or internal

## **GenerateCreateInstance**
```csproj
<FastNew_GenerateCreateInstance>true</FastNew_GenerateCreateInstance>
```  
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.CreateInstance` should be generated

## **GenerateTryCreateInstance**
```csproj
<FastNew_GenerateTryCreateInstance>true</FastNew_GenerateTryCreateInstance>
```  
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.TryCreateInstance` should be generated

## **GenerateTypeCreateInstance**
```csproj
<FastNew_GenerateTypeCreateInstance>true</FastNew_GenerateTypeCreateInstance>
```  
> Type:    **Boolean**  
> Default: `true`

Indicates whether methods `FastNew.GetCreateInstance` should be generated

## **NonPublicConstructorSupport**
```csproj
<FastNew_NonPublicConstructorSupport>true</FastNew_NonPublicConstructorSupport>
```   
> Type:    **Boolean**  
> Default: `true`

Indicates whether `CreateInstance` can use the non-public constructors.  
This also affects trimmable related attributes.

## **Namespace**
```csproj
<FastNew_Namespace>FastGenericNew</FastNew_Namespace>
```  
> Type:    **String**  
> Default: `FastGenericNew`

Specifies the namespace of the generated code.  
Could be set to `%EMPTY%` to use global namespace (No namespace)

----
TODO