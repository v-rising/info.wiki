Type: CheckInSunSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.DayNightCycle>()

		base.RequireSingletonForUpdate<ProjectM.Sun>()

		CloudManager cloudManager = UnityEngine.Resources.Load<CloudManager>("CloudManager") //(String path)
		this._CloudManager = cloudManager

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem
		ulong local5 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local6 = 0
		this._CloudsRectangles = local5
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CloudHits = local6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local7 = 0

		ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = singleton.DurationBeforeSunDamageAfterSunrise
		System.Int32 bloodMoonFrequency_Min = singleton.BloodMoonFrequency_Min
		ProjectM.DayTimeSpan dayTimeSpan = singleton.DayTimeSpan
		System.Int32 ambientBiome = singleton.AmbientBiome

		ProjectM.TimeOfDay timeOfDay = .TimeOfDay

		if (timeOfDay == 1)

		    System.Single timeSinceDayStart = .TimeSinceDayStart
		else
		    System.Int64 local32 = 1
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local35 = 0

		.ScheduleTimeInitialize(this, local2) //(CheckInSunSystem componentSystem, <>c__DisplayClass9_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local39 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1811A14A0
        endif
		 += 8

		INSN_1811A14A0:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local35, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local35) //(IntPtr markerPtr)

		if (constant48 != 0)
            goto INSN_1811A228A
        endif

		if (local32 == 0)
            goto INSN_1811A1528
        endif
		System.UInt32 local47 = local32 - 1

		INSN_1811A1528:

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_1811A2259
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Sun componentData = .GetComponentData<ProjectM.Sun>()
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.CloudCookieLight componentObject = .GetComponentObject<ProjectM.CloudCookieLight>(singletonEntity) //(Entity entity)

		UnityEngine.Transform transform = componentObject.transform

		UnityEngine.Vector3 right = .right
		System.Single single = right.z

		[instruction error - managed method being called is null]
		  = single.
		ulong local63 = 0

		Unity.Mathematics.float4x4 projectionMatrix = .GetProjectionMatrix()
		Unity.Mathematics.float4 float4 = projectionMatrix.c1
		Unity.Mathematics.float4 float42 = projectionMatrix.c2
		Unity.Mathematics.float4 float43 = projectionMatrix.c3
		ulong local70 = 0

		if (transform != 0)
            goto INSN_1811A1700
        endif

		.Clear()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local77 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1811A1812
        endif
		 += 8

		INSN_1811A1812:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows>()
		local47 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant83 != 0)
            goto INSN_1811A2295
        endif

		if (local47 == 0)
            goto INSN_1811A189D
        endif
		System.UInt32 local84 = local47 - 1
		local47 = local84
		if ( == 623) local47 = local84

		INSN_1811A189D:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local91 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_1811A191A
        endif
		 += 8

		INSN_1811A191A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights>()
		local47 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant99 != 0)
            goto INSN_1811A22A0
        endif

		if (local47 == 0)
            goto INSN_1811A19AB
        endif
		System.UInt32 local98 = local47 - 1
		local47 = local98
		if ( == 769) local47 = local98

		INSN_1811A19AB:

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		.Clear()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local107 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_1811A1A6F
        endif
		 += 8

		INSN_1811A1A6F:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits>()
		local47 += 1
		ulong local112 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant121 != 0)
            goto INSN_1811A22AB
        endif

		if (local47 == 0)
            goto INSN_1811A1B03
        endif
		System.UInt32 local114 = local47 - 1
		local47 = local114
		if ( == 969) local47 = local114

		INSN_1811A1B03:

		.WriteToDisplayClass()
		ulong local116 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1811A1D20
        endif

		T item = .Item

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_1811A1BD2
        endif

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_1811A1BD2
        endif

		.SetIfInSun(local112, 1, local116) //(Entity characterEntity, Single sunMultiplier, Single sunAddition)

		INSN_1811A1BD2:

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.CloudCookie componentData2 = .GetComponentData<ProjectM.CloudCookie>()
		ProjectM.CloudWrapModeEnum wrapMode = componentData2.WrapMode
		System.Byte local130 = wrapMode.value__

		ProjectM.CloudCookie componentData3 = .GetComponentData<ProjectM.CloudCookie>()

		if (wrapMode == constant149)
            goto INSN_1811A1CA2
        endif

		INSN_1811A1CA2:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.CloudLight>()

		if (boolean != False)
            goto INSN_1811A1CE9
        endif
		  =  * .

		INSN_1811A1CE9:
		local112 += 1

		System.Int32 length2 = .Length

		INSN_1811A1D20:

		[instruction error - managed method being called is null]

		if (length2 == 0)
            goto INSN_1811A1D49
        endif

		.SetIfInSun()

		INSN_1811A1D49:

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked

		if (allWaypointsUnlocked != False)
            goto INSN_1811A1FFF
        endif
		ulong local140 = 0

		if (allWaypointsUnlocked != False)
            goto INSN_1811A1DC0
        endif

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single2 = up.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single3 = zero.z
		ulong local148 = 0

		..ctor()

		UnityEngine.Transform transform2 = componentObject.transform

		UnityEngine.Vector3 forward = .forward
		System.Single single4 = forward.z

		Unity.Mathematics.double2 windVector = .GetWindVector()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant180 != 0)
            goto INSN_1811A22B6
        endif

		.WriteToDisplayClass(local140) //(<>c__DisplayClass9_2& displayClass)

		INSN_1811A1FFF:

		Unity.Physics.CollisionWorld collisionWorldAsync = .GetCollisionWorldAsync(local1) //(JobHandle& collisionWorldDeps)
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.
		  = collisionWorldAsync.

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		.set_Dependency()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency2 = .Dependency

		.ScheduleTimeInitialize()

		if (constant183 != 0)
            goto INSN_1811A2180
        endif

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast>()

		.set_Dependency()

		Unity.Jobs.JobHandle dependency3 = .Dependency

		s_RunWithoutJobSystemDelegateFieldNoBurst5.AddCollisionWorldDependency()

		INSN_1811A2259:
		return
		throw new System.NullReferenceException()

		INSN_1811A228A:

		INSN_1811A2295:

		INSN_1811A22A0:

		INSN_1811A22AB:

		INSN_1811A22B6:



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void SetIfInSun(Unity.Entities.Entity characterEntity, System.Single sunMultiplier, System.Single sunAddition)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.TakeDamageInSun componentData = .GetComponentData<ProjectM.TakeDamageInSun>()
		  = componentData.
		ProjectM.ModifiableFloat sunChargeUpTime = componentData.SunChargeUpTime
		ProjectM.ModifiableBool alwaysInSun = componentData.AlwaysInSun
		ProjectM.SequenceGUID chargeUpSequence = componentData.ChargeUpSequence
		ProjectM.SequenceState chargeUpSunbeamSequenceState = componentData.ChargeUpSunbeamSequenceState

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.TakeDamageInSun>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static System.Void TransformCloud(Unity.Entities.Entity entity, ProjectM.CloudCookie& cloudCookie, Unity.Transforms.LocalToWorld& localToWorld, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float3 lightRight, Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudRectangle>& cloudRectanglesList)
		System.Single scale = cloudCookie.Scale
		ulong local7 = 0
		ulong local8 = 0

		Unity.Assertions.Assert.IsTrue()
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z
		Unity.Mathematics.float4 float4 = projectionMatrix.c2

		Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		System.Single single2 = float42.z

		Unity.Mathematics.float4 float43 = Unity.Mathematics.math.mul()
		ulong local27 = 0

		[instruction error - managed method being called is null]

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant51 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant51' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.CheckInSunSystem.<>GetEntityQuery_ForTransformCloudShadows_From()
		this.<>TransformCloudShadows_entityQuery = constant53
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant63 = 1
		ulong local28 = 0
		ulong local29 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TransformCloudShadows", {'constant63' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TransformCloudShadows_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local32[0] = entityQueryDesc2
		System.Int64 local35 = 3
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudLight>()
		local36[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudCookie>()
		local36[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local36[2] = componentType4
		entityQueryDesc2.All = local36

		[instruction error - managed method being called is null]
		this.<>TransformCloudLights_entityQuery = constant85
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local43 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local43, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local47 = 0
		ulong local48 = 0
		System.Int32 constant95 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TransformCloudLights", {'constant95' (constant value of type System.UInt16)}, local47, local48) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TransformCloudLights_profilerMarker = intPtr3
		System.Int64 local50 = 1
		Unity.Entities.EntityQueryDesc[] local51 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local51[0] = entityQueryDesc3
		System.Int64 local54 = 2
		Unity.Entities.ComponentType[] local55 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local55[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TakeDamageInSun>()
		local55[1] = componentType6
		entityQueryDesc3.All = local55

		[instruction error - managed method being called is null]
		this.<>GatherCloudHits_entityQuery = constant114
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local61 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local61, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local65 = 0
		ulong local66 = 0
		System.Int32 constant124 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GatherCloudHits", {'constant124' (constant value of type System.UInt16)}, local65, local66) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GatherCloudHits_profilerMarker = intPtr4
		System.Int64 local68 = 1
		Unity.Entities.EntityQueryDesc[] local69 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local69[0] = entityQueryDesc4
		System.Int64 local72 = 2
		Unity.Entities.ComponentType[] local73 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local73[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local73[1] = componentType8
		entityQueryDesc4.All = local73

		[instruction error - managed method being called is null]
		this.<>DynamicClouds_entityQuery = constant143
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local79 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local79, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local80 = 0
		ulong local81 = 0
		System.Int32 constant149 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DynamicClouds", {'constant149' (constant value of type System.UInt16)}, local80, local81) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DynamicClouds_profilerMarker = intPtr5

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.CheckInSunSystem.<>GetEntityQuery_ForRayCast_From()
		System.Int64 local85 = 1
		this.<>RayCast_entityQuery = constant151
		Unity.Entities.ComponentType[] local86 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local86[0] = componentType9

		[instruction error - managed method being called is null]
		System.Int64 local89 = 1
		this._SingletonEntityQuery_DayNightCycle_7 = constant156
		Unity.Entities.ComponentType[] local90 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sun>()
		local90[0] = componentType10

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_Sun_8 = constant164
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTransformCloudShadows_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudCookie>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CloudLight>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTransformCloudLights_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudLight>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudCookie>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGatherCloudHits_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TakeDamageInSun>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDynamicClouds_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRayCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000FA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static System.Void Initialize$<>c__DisplayClass_TransformCloudShadows_RunWithoutJobSystem_00000103$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static System.Void Initialize$<>c__DisplayClass_TransformCloudLights_RunWithoutJobSystem_0000010C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CheckInSunSystem
	static System.Void Initialize$<>c__DisplayClass_GatherCloudHits_RunWithoutJobSystem_00000115$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


