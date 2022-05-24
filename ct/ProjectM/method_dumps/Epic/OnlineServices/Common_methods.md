Type: Common


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Common
	static System.Boolean IsOperationComplete(Epic.OnlineServices.Result result)
		System.Int32 local1 = result.value__

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_EResult_IsOperationComplete()
		local1 = int32

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Common
	static System.String ToString(Epic.OnlineServices.Result result)
		System.Int32 local1 = result.value__

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_EResult_ToString()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Common
	static Epic.OnlineServices.Result ToString(System.Byte[] byteArray, System.String& outBuffer)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local2, 1024) //(IntPtr& target, UInt32 size)

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ByteArray_ToString()
		System.Int32 local9 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)
		return local9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Common
	static System.String ToString(System.Byte[] byteArray)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Byte>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local1, 1024) //(IntPtr& target, UInt32 size)

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ByteArray_ToString()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local1, local1) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local1) //(IntPtr& value)
		return local1


