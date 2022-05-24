Type: PerformanceLoggerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local3 = 0
		this._FrameTimeArray = local1

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local5 = 0
		this._ClientFpsArray = local3

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local7 = 0
		this._ServerFpsArray = local5

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local9 = 0
		this._NetworkLatencyArray = local7

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkBytesSentPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkBytesReceivedPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkPacketsSentPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkPacketsReceivedPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkMessagesSentPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkMessagesReceivedPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkMessagesMaxBytesSentPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._NetworkMessagesMaxBytesReceivedPerSecondArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._PositionArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._SoundCpuUsageArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._SoundMemoryUsageArray = local9

		..ctor(600, null, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._ActiveHybridModelCountArray = local9

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()
		ulong local37 = 0
		this._SummaryBufferEntity = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PerformanceSummaryElement> dynamicBuffer = this.AddBuffer<ProjectM.PerformanceSummaryElement>(local37) //(Entity entity)

		Unity.Entities.World world = base.World

		ProjectM.ClientBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ClientBootstrapSystem>()
		this._ClientBootstrapSystem = existingSystem

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant68
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local5 = 0
		ulong local6 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup

		Unity.Entities.World world = base.World

		System.Single clientFrameTimeMs = ProjectM.PerformanceMonitoringUtility.GetClientFrameTimeMs(world) //(World world)
		System.Int32 _FpsCounter = this._FpsCounter
		_FpsCounter += 1
		this._FpsCounter = _FpsCounter
		this._Fps = _FpsCounter
		this._FpsCounter = local2
		this._NextFpsTime = realtimeSinceStartup

		ProjectM.ServerDebugViewData data = ProjectM.ServerDebugViewData.GetData()
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem = this._ClientBootstrapSystem

		Stunlock.Network.ClientTransportStats networkStats = _ClientBootstrapSystem.GetNetworkStats()

		Unity.Entities.World world2 = base.World

		ProjectM.Audio.StudioEventSystem existingSystem = world2.GetExistingSystem<ProjectM.Audio.StudioEventSystem>()

		existingSystem.GetPerformanceStatsUsage()

		Unity.Entities.World world3 = base.World

		ProjectM.Hybrid.HybridModelSystem existingSystem2 = world3.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()

		System.Int32 activeModelCount = existingSystem2.GetActiveModelCount()

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ulong local36 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local36) //(Entity entity)
		      = componentData.
		else
		endif
        
		ProjectM.ClientBootstrapSystem _ClientBootstrapSystem2 = this._ClientBootstrapSystem

		System.Single latency = _ClientBootstrapSystem2.Latency
		System.Single local42 = latency * 1000

		System.Int32 int32 = UnityEngine.Mathf.CeilToInt(local42) //(Single f)
		Unity.Collections.NativeArray`1<System.Single> _FrameTimeArray = this._FrameTimeArray
		_FrameTimeArray.m_Buffer = clientFrameTimeMs
		System.Int32 _Fps = this._Fps
		Unity.Collections.NativeArray`1<System.Int32> _ClientFpsArray = this._ClientFpsArray
		_ClientFpsArray.m_Buffer = _Fps
		Unity.Collections.NativeArray`1<System.Int32> _ServerFpsArray = this._ServerFpsArray
		_ServerFpsArray.m_Buffer = _Fps
		Unity.Collections.NativeArray`1<System.Int32> _NetworkLatencyArray = this._NetworkLatencyArray
		_NetworkLatencyArray.m_Buffer = int32
		System.Int32 _NextSnapshotIndex = this._NextSnapshotIndex
		Unity.Collections.NativeArray`1<System.Int32> _NetworkBytesSentPerSecondArray = this._NetworkBytesSentPerSecondArray
		_NetworkBytesSentPerSecondArray.m_Buffer = _NetworkLatencyArray
		Unity.Collections.NativeArray`1<System.Int32> _NetworkBytesReceivedPerSecondArray = this._NetworkBytesReceivedPerSecondArray
		_NetworkBytesReceivedPerSecondArray.m_Buffer = _NextSnapshotIndex
		System.Int32 _NextSnapshotIndex2 = this._NextSnapshotIndex
		Unity.Collections.NativeArray`1<System.Int32> _NetworkPacketsSentPerSecondArray = this._NetworkPacketsSentPerSecondArray
		_NetworkPacketsSentPerSecondArray.m_Buffer = _NetworkBytesReceivedPerSecondArray
		Unity.Collections.NativeArray`1<System.Int32> _NetworkPacketsReceivedPerSecondArray = this._NetworkPacketsReceivedPerSecondArray
		_NetworkPacketsReceivedPerSecondArray.m_Buffer = _NextSnapshotIndex2
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesSentPerSecondArray = this._NetworkMessagesSentPerSecondArray
		_NetworkMessagesSentPerSecondArray.m_Buffer = _NetworkPacketsReceivedPerSecondArray
		System.Int32 _NextSnapshotIndex3 = this._NextSnapshotIndex
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesReceivedPerSecondArray = this._NetworkMessagesReceivedPerSecondArray
		_NetworkMessagesReceivedPerSecondArray.m_Buffer = _NetworkPacketsReceivedPerSecondArray
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesMaxBytesSentPerSecondArray = this._NetworkMessagesMaxBytesSentPerSecondArray
		_NetworkMessagesMaxBytesSentPerSecondArray.m_Buffer = _NextSnapshotIndex3
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesMaxBytesReceivedPerSecondArray = this._NetworkMessagesMaxBytesReceivedPerSecondArray
		_NetworkMessagesMaxBytesReceivedPerSecondArray.m_Buffer = _NetworkMessagesMaxBytesSentPerSecondArray
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> _PositionArray = this._PositionArray
		_PositionArray.m_Buffer = 
		_PositionArray. = constant34
		Unity.Collections.NativeArray`1<System.Single> _SoundCpuUsageArray = this._SoundCpuUsageArray
		_SoundCpuUsageArray.m_Buffer = local42
		Unity.Collections.NativeArray`1<System.Int32> _SoundMemoryUsageArray = this._SoundMemoryUsageArray
		_SoundMemoryUsageArray.m_Buffer = _SoundCpuUsageArray
		Unity.Collections.NativeArray`1<System.Int32> _ActiveHybridModelCountArray = this._ActiveHybridModelCountArray
		_ActiveHybridModelCountArray.m_Buffer = activeModelCount
		System.Int32 _NextSnapshotIndex4 = this._NextSnapshotIndex
		_NextSnapshotIndex4 += 1
		System.UInt64 local80 = (System.UInt64) _NextSnapshotIndex4 / 600
		local80 += local80
		System.Int64 local81 = local80 * 600
		_NextSnapshotIndex4 -= local81
		this._NextSnapshotIndex = _NextSnapshotIndex4

		ProjectM.WorldFrame singleton = .GetSingleton()

		if (singleton > 600)
            goto INSN_180CE2A89
        endif
		ulong local84 = 0
		ulong local86 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		ulong local88 = 0

		System.Int64 totalAllocatedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalAllocatedMemoryLong()
		totalAllocatedMemoryLong += local84
		System.Int64 local90 = 1
		Unity.Entities.ComponentType[] local91 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local91[0] = componentType

		[instruction error - managed method being called is null]

		System.Int32 int322 = .CalculateEntityCount()
		System.Int64 local97 = 1
		Unity.Entities.ComponentType[] local98 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local98[0] = componentType2

		[instruction error - managed method being called is null]

		System.Int32 int323 = .CalculateEntityCount()

		Unity.Entities.World world4 = base.World
		System.Int64 local107 = 2

		..ctor()

		Unity.Entities.EntityManager entityManager2 = world4.EntityManager

		.GetAllArchetypes()

		System.Int32 length = .Length

		.Dispose()

		System.Boolean boolean2 = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean2 == False)
            goto INSN_180CE267B
        endif

		ProjectM.DayNightCycle singleton2 = this.GetSingleton<ProjectM.DayNightCycle>()
		System.Int32 ambientBiome = singleton2.AmbientBiome

		ProjectM.GameDateTime gameDateTimeNow = ProjectM.DayNightCycleExtensions.GetGameDateTimeNow()
		System.Byte hour = gameDateTimeNow.Hour

		INSN_180CE267B:
		System.Int64 local126 = 0xFFFFFFFF
		local126. = constant80
		local126. = ambientBiome
		local126. = constant80
		local126. = ambientBiome
		local126. = constant80
		local126. = ambientBiome
		local126. = constant80
		local126. = ambientBiome
		System.UInt32 local127 = local107 + 1
		local126.m_value = constant80
		local126. = ambientBiome
		local126. = constant80

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker()
		Unity.Collections.NativeArray`1<System.Single> _FrameTimeArray2 = this._FrameTimeArray

		.Calculate(_FrameTimeArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _ClientFpsArray2 = this._ClientFpsArray

		.Calculate(_ClientFpsArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _ServerFpsArray2 = this._ServerFpsArray

		.Calculate(_ServerFpsArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkLatencyArray2 = this._NetworkLatencyArray

		.Calculate(_NetworkLatencyArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkBytesSentPerSecondArray2 = this._NetworkBytesSentPerSecondArray

		.Calculate(_NetworkBytesSentPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkBytesReceivedPerSecondArray2 = this._NetworkBytesReceivedPerSecondArray

		.Calculate(_NetworkBytesReceivedPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkPacketsSentPerSecondArray2 = this._NetworkPacketsSentPerSecondArray

		.Calculate(_NetworkPacketsSentPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkPacketsReceivedPerSecondArray2 = this._NetworkPacketsReceivedPerSecondArray

		.Calculate(_NetworkPacketsReceivedPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesSentPerSecondArray2 = this._NetworkMessagesSentPerSecondArray

		.Calculate(_NetworkMessagesSentPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesReceivedPerSecondArray2 = this._NetworkMessagesReceivedPerSecondArray

		.Calculate(_NetworkMessagesReceivedPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesMaxBytesSentPerSecondArray2 = this._NetworkMessagesMaxBytesSentPerSecondArray

		.Calculate(_NetworkMessagesMaxBytesSentPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _NetworkMessagesMaxBytesReceivedPerSecondArray2 = this._NetworkMessagesMaxBytesReceivedPerSecondArray

		.Calculate(_NetworkMessagesMaxBytesReceivedPerSecondArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> _PositionArray2 = this._PositionArray

		.Calculate(_PositionArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Single> _SoundCpuUsageArray2 = this._SoundCpuUsageArray

		.Calculate(_SoundCpuUsageArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _SoundMemoryUsageArray2 = this._SoundMemoryUsageArray

		.Calculate(_SoundMemoryUsageArray2) //(NativeArray`1 array)
		Unity.Collections.NativeArray`1<System.Int32> _ActiveHybridModelCountArray2 = this._ActiveHybridModelCountArray

		.Calculate(_ActiveHybridModelCountArray2) //(NativeArray`1 array)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PerformanceSummaryElement> buffer = .GetBuffer<ProjectM.PerformanceSummaryElement>()
		buffer. = constant101
		buffer. = ambientBiome
		buffer. = constant101
		buffer. = ambientBiome
		buffer. = constant101
		buffer. = ambientBiome
		buffer. = constant101
		buffer. = ambientBiome
		buffer.m_Buffer = constant101
		buffer. = ambientBiome
		buffer. = constant101

		System.Int32 int324 = .Add()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.String string = System.String.Format("Performance summary for last {0} frames:", local169) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		System.String string2 = stringBuilder.ToString()

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string2) //(String value)

		System.String string3 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_180CE2A89:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Int32 GetArchetypeCount(Unity.Entities.World world)
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		.GetAllArchetypes(local2) //(NativeList`1 allArchetypes)

		System.Int32 length = .Length

		.Dispose()
		return length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	Unity.Mathematics.float2 GetCurrentControlledPosition()

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		    return componentData
		endif
        
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Int32 GetHourOfDay()

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)

		    ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		    System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		    System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		    System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise
		    System.Single durationBeforeSunDamageAfterSunrise = singleton.DurationBeforeSunDamageAfterSunrise
		    System.Int32 bloodMoonFrequency_Min = singleton.BloodMoonFrequency_Min
		    ProjectM.DayTimeSpan dayTimeSpan = singleton.DayTimeSpan
		    System.Int32 ambientBiome = singleton.AmbientBiome

		    ProjectM.GameDateTime gameDateTimeNow = ProjectM.DayNightCycleExtensions.GetGameDateTimeNow()
		    System.Byte hour = gameDateTimeNow.Hour
		    return hour
		endif
        
		return -1



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceLoggerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_10 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_11 = constant19
		return
		throw new System.NullReferenceException()


