Type: EcomInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void Checkout(Epic.OnlineServices.Ecom.CheckoutOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnCheckoutCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CheckoutOptionsInternal, Epic.OnlineServices.Ecom.CheckoutOptions>()
		Epic.OnlineServices.Ecom.OnCheckoutCallbackInternal onCheckoutCallbackInternal = new Epic.OnlineServices.Ecom.OnCheckoutCallbackInternal()
		ulong local8 = 0

		onCheckoutCallbackInternal..ctor(local8, {'OnCheckoutCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_Checkout(InnerHandle, local4, local4, onCheckoutCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCheckoutCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyEntitlementById(Epic.OnlineServices.Ecom.CopyEntitlementByIdOptions options, Epic.OnlineServices.Ecom.Entitlement& outEntitlement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyEntitlementByIdOptionsInternal, Epic.OnlineServices.Ecom.CopyEntitlementByIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyEntitlementById()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.EntitlementInternal, Epic.OnlineServices.Ecom.Entitlement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_Entitlement_Release(local8) //(IntPtr entitlement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyEntitlementByIndex(Epic.OnlineServices.Ecom.CopyEntitlementByIndexOptions options, Epic.OnlineServices.Ecom.Entitlement& outEntitlement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyEntitlementByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyEntitlementByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyEntitlementByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.EntitlementInternal, Epic.OnlineServices.Ecom.Entitlement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_Entitlement_Release(local8) //(IntPtr entitlement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyEntitlementByNameAndIndex(Epic.OnlineServices.Ecom.CopyEntitlementByNameAndIndexOptions options, Epic.OnlineServices.Ecom.Entitlement& outEntitlement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyEntitlementByNameAndIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyEntitlementByNameAndIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyEntitlementByNameAndIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.EntitlementInternal, Epic.OnlineServices.Ecom.Entitlement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_Entitlement_Release(local8) //(IntPtr entitlement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyItemById(Epic.OnlineServices.Ecom.CopyItemByIdOptions options, Epic.OnlineServices.Ecom.CatalogItem& outItem)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyItemByIdOptionsInternal, Epic.OnlineServices.Ecom.CopyItemByIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyItemById()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.CatalogItemInternal, Epic.OnlineServices.Ecom.CatalogItem>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_CatalogItem_Release(local8) //(IntPtr catalogItem)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyItemImageInfoByIndex(Epic.OnlineServices.Ecom.CopyItemImageInfoByIndexOptions options, Epic.OnlineServices.Ecom.KeyImageInfo& outImageInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyItemImageInfoByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyItemImageInfoByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyItemImageInfoByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.KeyImageInfoInternal, Epic.OnlineServices.Ecom.KeyImageInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_KeyImageInfo_Release(local8) //(IntPtr keyImageInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyItemReleaseByIndex(Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptions options, Epic.OnlineServices.Ecom.CatalogRelease& outRelease)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyItemReleaseByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyItemReleaseByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.CatalogReleaseInternal, Epic.OnlineServices.Ecom.CatalogRelease>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_CatalogRelease_Release(local8) //(IntPtr catalogRelease)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyOfferById(Epic.OnlineServices.Ecom.CopyOfferByIdOptions options, Epic.OnlineServices.Ecom.CatalogOffer& outOffer)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyOfferByIdOptionsInternal, Epic.OnlineServices.Ecom.CopyOfferByIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyOfferById()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.CatalogOfferInternal, Epic.OnlineServices.Ecom.CatalogOffer>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_CatalogOffer_Release(local8) //(IntPtr catalogOffer)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyOfferByIndex(Epic.OnlineServices.Ecom.CopyOfferByIndexOptions options, Epic.OnlineServices.Ecom.CatalogOffer& outOffer)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyOfferByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyOfferByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyOfferByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.CatalogOfferInternal, Epic.OnlineServices.Ecom.CatalogOffer>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_CatalogOffer_Release(local8) //(IntPtr catalogOffer)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyOfferImageInfoByIndex(Epic.OnlineServices.Ecom.CopyOfferImageInfoByIndexOptions options, Epic.OnlineServices.Ecom.KeyImageInfo& outImageInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyOfferImageInfoByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyOfferImageInfoByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyOfferImageInfoByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.KeyImageInfoInternal, Epic.OnlineServices.Ecom.KeyImageInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_KeyImageInfo_Release(local8) //(IntPtr keyImageInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyOfferItemByIndex(Epic.OnlineServices.Ecom.CopyOfferItemByIndexOptions options, Epic.OnlineServices.Ecom.CatalogItem& outItem)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyOfferItemByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyOfferItemByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyOfferItemByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.CatalogItemInternal, Epic.OnlineServices.Ecom.CatalogItem>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_CatalogItem_Release(local8) //(IntPtr catalogItem)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyTransactionById(Epic.OnlineServices.Ecom.CopyTransactionByIdOptions options, Epic.OnlineServices.Ecom.Transaction& outTransaction)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyTransactionByIdOptionsInternal, Epic.OnlineServices.Ecom.CopyTransactionByIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyTransactionById()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.Transaction>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	Epic.OnlineServices.Result CopyTransactionByIndex(Epic.OnlineServices.Ecom.CopyTransactionByIndexOptions options, Epic.OnlineServices.Ecom.Transaction& outTransaction)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal, Epic.OnlineServices.Ecom.CopyTransactionByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_CopyTransactionByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.Transaction>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetEntitlementsByNameCount(Epic.OnlineServices.Ecom.GetEntitlementsByNameCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetEntitlementsByNameCountOptionsInternal, Epic.OnlineServices.Ecom.GetEntitlementsByNameCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetEntitlementsByNameCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetEntitlementsCount(Epic.OnlineServices.Ecom.GetEntitlementsCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetEntitlementsCountOptionsInternal, Epic.OnlineServices.Ecom.GetEntitlementsCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetEntitlementsCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetItemImageInfoCount(Epic.OnlineServices.Ecom.GetItemImageInfoCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetItemImageInfoCountOptionsInternal, Epic.OnlineServices.Ecom.GetItemImageInfoCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetItemImageInfoCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetItemReleaseCount(Epic.OnlineServices.Ecom.GetItemReleaseCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetItemReleaseCountOptionsInternal, Epic.OnlineServices.Ecom.GetItemReleaseCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetItemReleaseCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetOfferCount(Epic.OnlineServices.Ecom.GetOfferCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetOfferCountOptionsInternal, Epic.OnlineServices.Ecom.GetOfferCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetOfferCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetOfferImageInfoCount(Epic.OnlineServices.Ecom.GetOfferImageInfoCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetOfferImageInfoCountOptionsInternal, Epic.OnlineServices.Ecom.GetOfferImageInfoCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetOfferImageInfoCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetOfferItemCount(Epic.OnlineServices.Ecom.GetOfferItemCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetOfferItemCountOptionsInternal, Epic.OnlineServices.Ecom.GetOfferItemCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetOfferItemCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.UInt32 GetTransactionCount(Epic.OnlineServices.Ecom.GetTransactionCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.GetTransactionCountOptionsInternal, Epic.OnlineServices.Ecom.GetTransactionCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_GetTransactionCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void QueryEntitlements(Epic.OnlineServices.Ecom.QueryEntitlementsOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnQueryEntitlementsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.QueryEntitlementsOptionsInternal, Epic.OnlineServices.Ecom.QueryEntitlementsOptions>()
		Epic.OnlineServices.Ecom.OnQueryEntitlementsCallbackInternal onQueryEntitlementsCallbackInternal = new Epic.OnlineServices.Ecom.OnQueryEntitlementsCallbackInternal()
		ulong local8 = 0

		onQueryEntitlementsCallbackInternal..ctor(local8, {'OnQueryEntitlementsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_QueryEntitlements(InnerHandle, local4, local4, onQueryEntitlementsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryEntitlementsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void QueryOffers(Epic.OnlineServices.Ecom.QueryOffersOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnQueryOffersCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.QueryOffersOptionsInternal, Epic.OnlineServices.Ecom.QueryOffersOptions>()
		Epic.OnlineServices.Ecom.OnQueryOffersCallbackInternal onQueryOffersCallbackInternal = new Epic.OnlineServices.Ecom.OnQueryOffersCallbackInternal()
		ulong local8 = 0

		onQueryOffersCallbackInternal..ctor(local8, {'OnQueryOffersCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_QueryOffers(InnerHandle, local4, local4, onQueryOffersCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryOffersCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void QueryOwnership(Epic.OnlineServices.Ecom.QueryOwnershipOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnQueryOwnershipCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.QueryOwnershipOptionsInternal, Epic.OnlineServices.Ecom.QueryOwnershipOptions>()
		Epic.OnlineServices.Ecom.OnQueryOwnershipCallbackInternal onQueryOwnershipCallbackInternal = new Epic.OnlineServices.Ecom.OnQueryOwnershipCallbackInternal()
		ulong local8 = 0

		onQueryOwnershipCallbackInternal..ctor(local8, {'OnQueryOwnershipCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_QueryOwnership(InnerHandle, local4, local4, onQueryOwnershipCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryOwnershipCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void QueryOwnershipToken(Epic.OnlineServices.Ecom.QueryOwnershipTokenOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.QueryOwnershipTokenOptionsInternal, Epic.OnlineServices.Ecom.QueryOwnershipTokenOptions>()
		Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallbackInternal onQueryOwnershipTokenCallbackInternal = new Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallbackInternal()
		ulong local8 = 0

		onQueryOwnershipTokenCallbackInternal..ctor(local8, {'OnQueryOwnershipTokenCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_QueryOwnershipToken(InnerHandle, local4, local4, onQueryOwnershipTokenCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryOwnershipTokenCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	System.Void RedeemEntitlements(Epic.OnlineServices.Ecom.RedeemEntitlementsOptions options, System.Object clientData, Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.RedeemEntitlementsOptionsInternal, Epic.OnlineServices.Ecom.RedeemEntitlementsOptions>()
		Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallbackInternal onRedeemEntitlementsCallbackInternal = new Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallbackInternal()
		ulong local8 = 0

		onRedeemEntitlementsCallbackInternal..ctor(local8, {'OnRedeemEntitlementsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_RedeemEntitlements(InnerHandle, local4, local4, onRedeemEntitlementsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRedeemEntitlementsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnCheckoutCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnCheckoutCallback, Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal, Epic.OnlineServices.Ecom.CheckoutCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnQueryEntitlementsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnQueryEntitlementsCallback, Epic.OnlineServices.Ecom.QueryEntitlementsCallbackInfoInternal, Epic.OnlineServices.Ecom.QueryEntitlementsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnQueryOffersCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnQueryOffersCallback, Epic.OnlineServices.Ecom.QueryOffersCallbackInfoInternal, Epic.OnlineServices.Ecom.QueryOffersCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnQueryOwnershipCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnQueryOwnershipCallback, Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal, Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnQueryOwnershipTokenCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnQueryOwnershipTokenCallback, Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal, Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.EcomInterface
	static System.Void OnRedeemEntitlementsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Ecom.OnRedeemEntitlementsCallback, Epic.OnlineServices.Ecom.RedeemEntitlementsCallbackInfoInternal, Epic.OnlineServices.Ecom.RedeemEntitlementsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


