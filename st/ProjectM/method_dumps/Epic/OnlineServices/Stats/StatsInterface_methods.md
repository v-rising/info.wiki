Type: StatsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	Epic.OnlineServices.Result CopyStatByIndex(Epic.OnlineServices.Stats.CopyStatByIndexOptions options, Epic.OnlineServices.Stats.Stat& outStat)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.CopyStatByIndexOptionsInternal, Epic.OnlineServices.Stats.CopyStatByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Stats_CopyStatByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Stats.StatInternal, Epic.OnlineServices.Stats.Stat>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Stats_Stat_Release(local8) //(IntPtr stat)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	Epic.OnlineServices.Result CopyStatByName(Epic.OnlineServices.Stats.CopyStatByNameOptions options, Epic.OnlineServices.Stats.Stat& outStat)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.CopyStatByNameOptionsInternal, Epic.OnlineServices.Stats.CopyStatByNameOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Stats_CopyStatByName()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Stats.StatInternal, Epic.OnlineServices.Stats.Stat>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Stats_Stat_Release(local8) //(IntPtr stat)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	System.UInt32 GetStatsCount(Epic.OnlineServices.Stats.GetStatCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.GetStatCountOptionsInternal, Epic.OnlineServices.Stats.GetStatCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Stats_GetStatsCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	System.Void IngestStat(Epic.OnlineServices.Stats.IngestStatOptions options, System.Object clientData, Epic.OnlineServices.Stats.OnIngestStatCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.IngestStatOptionsInternal, Epic.OnlineServices.Stats.IngestStatOptions>()
		Epic.OnlineServices.Stats.OnIngestStatCompleteCallbackInternal onIngestStatCompleteCallbackInternal = new Epic.OnlineServices.Stats.OnIngestStatCompleteCallbackInternal()
		ulong local8 = 0

		onIngestStatCompleteCallbackInternal..ctor(local8, {'OnIngestStatCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Stats_IngestStat(InnerHandle, local4, local4, onIngestStatCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnIngestStatCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	System.Void QueryStats(Epic.OnlineServices.Stats.QueryStatsOptions options, System.Object clientData, Epic.OnlineServices.Stats.OnQueryStatsCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Stats.QueryStatsOptionsInternal, Epic.OnlineServices.Stats.QueryStatsOptions>()
		Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInternal onQueryStatsCompleteCallbackInternal = new Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInternal()
		ulong local8 = 0

		onQueryStatsCompleteCallbackInternal..ctor(local8, {'OnQueryStatsCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Stats_QueryStats(InnerHandle, local4, local4, onQueryStatsCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryStatsCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	static System.Void OnIngestStatCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Stats.OnIngestStatCompleteCallback, Epic.OnlineServices.Stats.IngestStatCompleteCallbackInfoInternal, Epic.OnlineServices.Stats.IngestStatCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Stats.StatsInterface
	static System.Void OnQueryStatsCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Stats.OnQueryStatsCompleteCallback, Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInfoInternal, Epic.OnlineServices.Stats.OnQueryStatsCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


