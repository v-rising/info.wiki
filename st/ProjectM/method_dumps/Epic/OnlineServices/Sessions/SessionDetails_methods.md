Type: SessionDetails


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	Epic.OnlineServices.Result CopyInfo(Epic.OnlineServices.Sessions.SessionDetailsCopyInfoOptions options, Epic.OnlineServices.Sessions.SessionDetailsInfo& outSessionInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsCopyInfoOptionsInternal, Epic.OnlineServices.Sessions.SessionDetailsCopyInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionDetails_CopyInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsInfoInternal, Epic.OnlineServices.Sessions.SessionDetailsInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_SessionDetails_Info_Release(local8) //(IntPtr sessionInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	Epic.OnlineServices.Result CopySessionAttributeByIndex(Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByIndexOptions options, Epic.OnlineServices.Sessions.SessionDetailsAttribute& outSessionAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByIndexOptionsInternal, Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionDetails_CopySessionAttributeByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal, Epic.OnlineServices.Sessions.SessionDetailsAttribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_SessionDetails_Attribute_Release(local8) //(IntPtr sessionAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	Epic.OnlineServices.Result CopySessionAttributeByKey(Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByKeyOptions options, Epic.OnlineServices.Sessions.SessionDetailsAttribute& outSessionAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByKeyOptionsInternal, Epic.OnlineServices.Sessions.SessionDetailsCopySessionAttributeByKeyOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionDetails_CopySessionAttributeByKey()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetailsAttributeInternal, Epic.OnlineServices.Sessions.SessionDetailsAttribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_SessionDetails_Attribute_Release(local8) //(IntPtr sessionAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	System.UInt32 GetSessionAttributeCount(Epic.OnlineServices.Sessions.SessionDetailsGetSessionAttributeCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionDetailsGetSessionAttributeCountOptionsInternal, Epic.OnlineServices.Sessions.SessionDetailsGetSessionAttributeCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_SessionDetails_GetSessionAttributeCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionDetails
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_SessionDetails_Release(InnerHandle) //(IntPtr sessionHandle)
		return


