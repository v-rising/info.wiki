Type: Transaction


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	Epic.OnlineServices.Result CopyEntitlementByIndex(Epic.OnlineServices.Ecom.TransactionCopyEntitlementByIndexOptions options, Epic.OnlineServices.Ecom.Entitlement& outEntitlement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.TransactionCopyEntitlementByIndexOptionsInternal, Epic.OnlineServices.Ecom.TransactionCopyEntitlementByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_Transaction_CopyEntitlementByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.EntitlementInternal, Epic.OnlineServices.Ecom.Entitlement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Ecom_Entitlement_Release(local8) //(IntPtr entitlement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	System.UInt32 GetEntitlementsCount(Epic.OnlineServices.Ecom.TransactionGetEntitlementsCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Ecom.TransactionGetEntitlementsCountOptionsInternal, Epic.OnlineServices.Ecom.TransactionGetEntitlementsCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Ecom_Transaction_GetEntitlementsCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	Epic.OnlineServices.Result GetTransactionId(System.String& outBuffer)
		System.Int32 65 = 65

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Ecom_Transaction_GetTransactionId()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.Transaction
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Ecom_Transaction_Release(InnerHandle) //(IntPtr transaction)
		return


