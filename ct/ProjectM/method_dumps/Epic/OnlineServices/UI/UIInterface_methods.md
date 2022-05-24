Type: UIInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	Epic.OnlineServices.Result AcknowledgeEventId(Epic.OnlineServices.UI.AcknowledgeEventIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.AcknowledgeEventIdOptionsInternal, Epic.OnlineServices.UI.AcknowledgeEventIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UI_AcknowledgeEventId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.UInt64 AddNotifyDisplaySettingsUpdated(Epic.OnlineServices.UI.AddNotifyDisplaySettingsUpdatedOptions options, System.Object clientData, Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.AddNotifyDisplaySettingsUpdatedOptionsInternal, Epic.OnlineServices.UI.AddNotifyDisplaySettingsUpdatedOptions>()
		Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInternal onDisplaySettingsUpdatedCallbackInternal = new Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInternal()
		ulong local8 = 0

		onDisplaySettingsUpdatedCallbackInternal..ctor(local8, {'OnDisplaySettingsUpdatedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_UI_AddNotifyDisplaySettingsUpdated(InnerHandle, local4, local4, onDisplaySettingsUpdatedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDisplaySettingsUpdatedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Boolean GetFriendsVisible(Epic.OnlineServices.UI.GetFriendsVisibleOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.GetFriendsVisibleOptionsInternal, Epic.OnlineServices.UI.GetFriendsVisibleOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_UI_GetFriendsVisible(InnerHandle, local3) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	Epic.OnlineServices.UI.NotificationLocation GetNotificationLocationPreference()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.UI.NotificationLocation notificationLocation = Epic.OnlineServices.Bindings.EOS_UI_GetNotificationLocationPreference(InnerHandle) //(IntPtr handle)
		return notificationLocation



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	Epic.OnlineServices.UI.KeyCombination GetToggleFriendsKey(Epic.OnlineServices.UI.GetToggleFriendsKeyOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.GetToggleFriendsKeyOptionsInternal, Epic.OnlineServices.UI.GetToggleFriendsKeyOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.UI.KeyCombination keyCombination = Epic.OnlineServices.Bindings.EOS_UI_GetToggleFriendsKey(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = keyCombination.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Void HideFriends(Epic.OnlineServices.UI.HideFriendsOptions options, System.Object clientData, Epic.OnlineServices.UI.OnHideFriendsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.HideFriendsOptionsInternal, Epic.OnlineServices.UI.HideFriendsOptions>()
		Epic.OnlineServices.UI.OnHideFriendsCallbackInternal onHideFriendsCallbackInternal = new Epic.OnlineServices.UI.OnHideFriendsCallbackInternal()
		ulong local8 = 0

		onHideFriendsCallbackInternal..ctor(local8, {'OnHideFriendsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UI_HideFriends(InnerHandle, local4, local4, onHideFriendsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnHideFriendsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Boolean IsValidKeyCombination(Epic.OnlineServices.UI.KeyCombination keyCombination)
		System.Int32 local2 = keyCombination.value__
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_UI_IsValidKeyCombination()
		local2 = int32

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Void RemoveNotifyDisplaySettingsUpdated(System.UInt64 id)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(id) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UI_RemoveNotifyDisplaySettingsUpdated(InnerHandle, id) //(IntPtr handle, UInt64 id)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	Epic.OnlineServices.Result SetDisplayPreference(Epic.OnlineServices.UI.SetDisplayPreferenceOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.SetDisplayPreferenceOptionsInternal, Epic.OnlineServices.UI.SetDisplayPreferenceOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UI_SetDisplayPreference(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	Epic.OnlineServices.Result SetToggleFriendsKey(Epic.OnlineServices.UI.SetToggleFriendsKeyOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.SetToggleFriendsKeyOptionsInternal, Epic.OnlineServices.UI.SetToggleFriendsKeyOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UI_SetToggleFriendsKey(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	System.Void ShowFriends(Epic.OnlineServices.UI.ShowFriendsOptions options, System.Object clientData, Epic.OnlineServices.UI.OnShowFriendsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UI.ShowFriendsOptionsInternal, Epic.OnlineServices.UI.ShowFriendsOptions>()
		Epic.OnlineServices.UI.OnShowFriendsCallbackInternal onShowFriendsCallbackInternal = new Epic.OnlineServices.UI.OnShowFriendsCallbackInternal()
		ulong local8 = 0

		onShowFriendsCallbackInternal..ctor(local8, {'OnShowFriendsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UI_ShowFriends(InnerHandle, local4, local4, onShowFriendsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnShowFriendsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	static System.Void OnDisplaySettingsUpdatedCallbackInternalImplementation(System.IntPtr data)

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallback, Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfoInternal, Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)
            goto INSN_181DC1D6E
        endif

		[instruction error - managed method being called is null]

		INSN_181DC1D6E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	static System.Void OnHideFriendsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UI.OnHideFriendsCallback, Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal, Epic.OnlineServices.UI.HideFriendsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.UIInterface
	static System.Void OnShowFriendsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UI.OnShowFriendsCallback, Epic.OnlineServices.UI.ShowFriendsCallbackInfoInternal, Epic.OnlineServices.UI.ShowFriendsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


