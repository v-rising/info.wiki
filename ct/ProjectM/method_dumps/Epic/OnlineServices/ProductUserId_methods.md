Type: ProductUserId


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	static Epic.OnlineServices.ProductUserId FromString(System.String productUserIdString)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet(local1, productUserIdString) //(IntPtr& target, String source)

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_ProductUserId_FromString(local1) //(IntPtr productUserIdString)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>(intPtr, local1) //(IntPtr source, T& target)
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	System.Boolean IsValid()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_ProductUserId_IsValid(InnerHandle) //(IntPtr accountId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	Epic.OnlineServices.Result ToString(System.String& outBuffer)
		System.Int32 33 = 33

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ProductUserId_ToString()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProductUserId
	System.String ToString()
		System.Int32 33 = 33

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ProductUserId_ToString()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local1


