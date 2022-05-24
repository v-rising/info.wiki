Type: AchievementsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.UInt64 AddNotifyAchievementsUnlocked(Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedOptions options, System.Object clientData, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedOptionsInternal, Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedOptions>()
		Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInternal onAchievementsUnlockedCallbackInternal = new Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInternal()
		ulong local8 = 0

		onAchievementsUnlockedCallbackInternal..ctor(local8, {'OnAchievementsUnlockedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Achievements_AddNotifyAchievementsUnlocked(InnerHandle, local4, local4, onAchievementsUnlockedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAchievementsUnlockedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.UInt64 AddNotifyAchievementsUnlockedV2(Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedV2Options options, System.Object clientData, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2 notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedV2OptionsInternal, Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedV2Options>()
		Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Internal onAchievementsUnlockedCallbackV2Internal = new Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Internal()
		ulong local8 = 0

		onAchievementsUnlockedCallbackV2Internal..ctor(local8, {'OnAchievementsUnlockedCallbackV2InternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Achievements_AddNotifyAchievementsUnlockedV2(InnerHandle, local4, local4, onAchievementsUnlockedCallbackV2Internal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAchievementsUnlockedCallbackV2Internal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyAchievementDefinitionByAchievementId(Epic.OnlineServices.Achievements.CopyAchievementDefinitionByAchievementIdOptions options, Epic.OnlineServices.Achievements.Definition& outDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyAchievementDefinitionByAchievementIdOptionsInternal, Epic.OnlineServices.Achievements.CopyAchievementDefinitionByAchievementIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyAchievementDefinitionByAchievementId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.DefinitionInternal, Epic.OnlineServices.Achievements.Definition>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_Definition_Release(local8) //(IntPtr achievementDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyAchievementDefinitionByIndex(Epic.OnlineServices.Achievements.CopyAchievementDefinitionByIndexOptions options, Epic.OnlineServices.Achievements.Definition& outDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyAchievementDefinitionByIndexOptionsInternal, Epic.OnlineServices.Achievements.CopyAchievementDefinitionByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyAchievementDefinitionByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.DefinitionInternal, Epic.OnlineServices.Achievements.Definition>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_Definition_Release(local8) //(IntPtr achievementDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyAchievementDefinitionV2ByAchievementId(Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByAchievementIdOptions options, Epic.OnlineServices.Achievements.DefinitionV2& outDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByAchievementIdOptionsInternal, Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByAchievementIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.DefinitionV2Internal, Epic.OnlineServices.Achievements.DefinitionV2>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_DefinitionV2_Release(local8) //(IntPtr achievementDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyAchievementDefinitionV2ByIndex(Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByIndexOptions options, Epic.OnlineServices.Achievements.DefinitionV2& outDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByIndexOptionsInternal, Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyAchievementDefinitionV2ByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.DefinitionV2Internal, Epic.OnlineServices.Achievements.DefinitionV2>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_DefinitionV2_Release(local8) //(IntPtr achievementDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyPlayerAchievementByAchievementId(Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptions options, Epic.OnlineServices.Achievements.PlayerAchievement& outAchievement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptionsInternal, Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyPlayerAchievementByAchievementId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.PlayerAchievementInternal, Epic.OnlineServices.Achievements.PlayerAchievement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_PlayerAchievement_Release(local8) //(IntPtr achievement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyPlayerAchievementByIndex(Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptions options, Epic.OnlineServices.Achievements.PlayerAchievement& outAchievement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptionsInternal, Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyPlayerAchievementByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.PlayerAchievementInternal, Epic.OnlineServices.Achievements.PlayerAchievement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_PlayerAchievement_Release(local8) //(IntPtr achievement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyUnlockedAchievementByAchievementId(Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptions options, Epic.OnlineServices.Achievements.UnlockedAchievement& outAchievement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptionsInternal, Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyUnlockedAchievementByAchievementId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.UnlockedAchievementInternal, Epic.OnlineServices.Achievements.UnlockedAchievement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_UnlockedAchievement_Release(local8) //(IntPtr achievement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	Epic.OnlineServices.Result CopyUnlockedAchievementByIndex(Epic.OnlineServices.Achievements.CopyUnlockedAchievementByIndexOptions options, Epic.OnlineServices.Achievements.UnlockedAchievement& outAchievement)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.CopyUnlockedAchievementByIndexOptionsInternal, Epic.OnlineServices.Achievements.CopyUnlockedAchievementByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Achievements_CopyUnlockedAchievementByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Achievements.UnlockedAchievementInternal, Epic.OnlineServices.Achievements.UnlockedAchievement>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Achievements_UnlockedAchievement_Release(local8) //(IntPtr achievement)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.UInt32 GetAchievementDefinitionCount(Epic.OnlineServices.Achievements.GetAchievementDefinitionCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.GetAchievementDefinitionCountOptionsInternal, Epic.OnlineServices.Achievements.GetAchievementDefinitionCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Achievements_GetAchievementDefinitionCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.UInt32 GetPlayerAchievementCount(Epic.OnlineServices.Achievements.GetPlayerAchievementCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.GetPlayerAchievementCountOptionsInternal, Epic.OnlineServices.Achievements.GetPlayerAchievementCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Achievements_GetPlayerAchievementCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.UInt32 GetUnlockedAchievementCount(Epic.OnlineServices.Achievements.GetUnlockedAchievementCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.GetUnlockedAchievementCountOptionsInternal, Epic.OnlineServices.Achievements.GetUnlockedAchievementCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Achievements_GetUnlockedAchievementCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void QueryDefinitions(Epic.OnlineServices.Achievements.QueryDefinitionsOptions options, System.Object clientData, Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.QueryDefinitionsOptionsInternal, Epic.OnlineServices.Achievements.QueryDefinitionsOptions>()
		Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInternal onQueryDefinitionsCompleteCallbackInternal = new Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInternal()
		ulong local8 = 0

		onQueryDefinitionsCompleteCallbackInternal..ctor(local8, {'OnQueryDefinitionsCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Achievements_QueryDefinitions(InnerHandle, local4, local4, onQueryDefinitionsCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryDefinitionsCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void QueryPlayerAchievements(Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptions options, System.Object clientData, Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptionsInternal, Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptions>()
		Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInternal onQueryPlayerAchievementsCompleteCallbackInternal = new Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInternal()
		ulong local8 = 0

		onQueryPlayerAchievementsCompleteCallbackInternal..ctor(local8, {'OnQueryPlayerAchievementsCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Achievements_QueryPlayerAchievements(InnerHandle, local4, local4, onQueryPlayerAchievementsCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryPlayerAchievementsCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void RemoveNotifyAchievementsUnlocked(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Achievements_RemoveNotifyAchievementsUnlocked(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	System.Void UnlockAchievements(Epic.OnlineServices.Achievements.UnlockAchievementsOptions options, System.Object clientData, Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Achievements.UnlockAchievementsOptionsInternal, Epic.OnlineServices.Achievements.UnlockAchievementsOptions>()
		Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInternal onUnlockAchievementsCompleteCallbackInternal = new Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInternal()
		ulong local8 = 0

		onUnlockAchievementsCompleteCallbackInternal..ctor(local8, {'OnUnlockAchievementsCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Achievements_UnlockAchievements(InnerHandle, local4, local4, onUnlockAchievementsCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUnlockAchievementsCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	static System.Void OnAchievementsUnlockedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallback, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfoInternal, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	static System.Void OnAchievementsUnlockedCallbackV2InternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2InfoInternal, Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2Info>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	static System.Void OnQueryDefinitionsCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallback, Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInfoInternal, Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	static System.Void OnQueryPlayerAchievementsCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallback, Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfoInternal, Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Achievements.AchievementsInterface
	static System.Void OnUnlockAchievementsCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallback, Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal, Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


