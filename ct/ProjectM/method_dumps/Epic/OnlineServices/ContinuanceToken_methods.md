Type: ContinuanceToken


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ContinuanceToken
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ContinuanceToken
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ContinuanceToken
	Epic.OnlineServices.Result ToString(System.String& outBuffer)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ContinuanceToken_ToString()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ContinuanceToken
	System.String ToString()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ContinuanceToken_ToString()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local1


