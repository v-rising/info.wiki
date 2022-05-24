Type: EpicAccountId


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	static Epic.OnlineServices.EpicAccountId FromString(System.String accountIdString)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet(local1, accountIdString) //(IntPtr& target, String source)

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_EpicAccountId_FromString(local1) //(IntPtr accountIdString)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>(intPtr, local1) //(IntPtr source, T& target)
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	System.Boolean IsValid()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_EpicAccountId_IsValid(InnerHandle) //(IntPtr accountId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	Epic.OnlineServices.Result ToString(System.String& outBuffer)
		System.Int32 33 = 33

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_EpicAccountId_ToString()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.EpicAccountId
	System.String ToString()
		System.Int32 33 = 33

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_EpicAccountId_ToString()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local1


