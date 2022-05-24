Type: TitleStorageFileTransferRequest


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	Epic.OnlineServices.Result CancelRequest()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorageFileTransferRequest_CancelRequest(InnerHandle) //(IntPtr handle)
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	Epic.OnlineServices.Result GetFileRequestState()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorageFileTransferRequest_GetFileRequestState(InnerHandle) //(IntPtr handle)
		return result



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	Epic.OnlineServices.Result GetFilename(System.String& outStringBuffer)
		System.Int32 64 = 64

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_TitleStorageFileTransferRequest_GetFilename()
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet(local2, outStringBuffer) //(IntPtr source, String& target)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.TitleStorageFileTransferRequest
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_TitleStorageFileTransferRequest_Release(InnerHandle) //(IntPtr titleStorageFileTransferHandle)
		return


