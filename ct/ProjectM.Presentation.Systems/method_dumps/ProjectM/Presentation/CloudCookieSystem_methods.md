Type: CloudCookieSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(300, 4) //(Int32 initialCapacity, Allocator allocator)
		this._Clouds = local1

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()

		base.RequireSingletonForUpdate<ProjectM.DayNightCycle>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local8 = 0
		System.Int32 96 = 96
		ProjectM.CloudCookieLight _CloudCookieLight = this._CloudCookieLight
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_CloudCookieLight, local12) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local16 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(local16, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local24 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local16) //(IntPtr markerPtr)

		    if (constant33 != 0)
                goto INSN_182D535C3
            endif

		    if (local24 != 0)
		        System.UInt32 local26 = local24 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		endif
        
		ulong local29 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_CloudCookieLight, local29) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_182D5357A
        endif

		System.Boolean isActiveAndEnabled = _CloudCookieLight.isActiveAndEnabled

		if (isActiveAndEnabled == False)
            goto INSN_182D5357A
        endif
		_CloudCookieLight.DotsSystemControlUpdate = True
		  = _CloudCookieLight.
		  = _CloudCookieLight.
		  = _CloudCookieLight.
		  = _CloudCookieLight.
		  = _CloudCookieLight.
		  = _CloudCookieLight.

		ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = singleton.DurationBeforeSunDamageAfterSunrise
		System.Int32 bloodMoonFrequency_Min = singleton.BloodMoonFrequency_Min
		ProjectM.DayTimeSpan dayTimeSpan = singleton.DayTimeSpan
		System.Int32 ambientBiome = singleton.AmbientBiome

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		..ctor()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = single2.

		..ctor()
		ulong local60 = 0

		System.Boolean boolean3 = .Raycast(local1, local1) //(Ray ray, Single& enter)

		if (boolean3 == False)
            goto INSN_182D531A4
        endif

		[instruction error - managed method being called is null]
		  = boolean3.

		[instruction error - managed method being called is null]
		  = boolean3.

		INSN_182D531A4:

		Unity.Mathematics.float4x4 projectionMatrixStable = .GetProjectionMatrixStable()
		Unity.Mathematics.float4 float4 = projectionMatrixStable.c1
		Unity.Mathematics.float4 float42 = projectionMatrixStable.c2
		Unity.Mathematics.float4 float43 = projectionMatrixStable.c3

		UnityEngine.Transform transform = _CloudCookieLight.transform

		UnityEngine.Vector3 right = .right
		System.Single single3 = right.z

		[instruction error - managed method being called is null]
		  = single3.
		Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace> _Clouds = this._Clouds

		.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TransformAndCullCloudShadows_entityQuery = this.<>TransformAndCullCloudShadows_entityQuery
		ulong local85 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182D532F9
        endif
		 += 8

		INSN_182D532F9:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TransformAndCullCloudShadows_profilerMarker = this.<>TransformAndCullCloudShadows_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows>()
		local8 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local1 != 0)
            goto INSN_182D535CE
        endif

		if (local8 == 0)
            goto INSN_182D5337B
        endif
		System.Int32 -1 = 4294967295

		INSN_182D5337B:

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local99 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182D53415
        endif
		 += 8

		INSN_182D53415:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local1 != 0)
            goto INSN_182D535D9
        endif

		[instruction error - managed method being called is null]

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get(local1) //(ComponentSystemBase systemBase)
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked

		System.Int32 length2 = .Length

		UnityEngine.Transform transform2 = _CloudCookieLight.transform

		UnityEngine.Vector3 forward = .forward
		System.Single single4 = forward.z
		System.Boolean local115 =  == 0
		length2 -= length

		_CloudCookieLight.SetDataAndDispatch()

		INSN_182D5357A:
		return
		throw new System.NullReferenceException()

		INSN_182D535C3:

		INSN_182D535CE:

		INSN_182D535D9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static System.Boolean CalculateCloud(ProjectM.CloudCookie& cloudCookie, Unity.Transforms.LocalToWorld& localToWorld, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float3& lightRight, ProjectM.CloudInProjectionSpace& result)
		ulong local5 = 0
		System.Single scale = cloudCookie.Scale

		Unity.Assertions.Assert.IsTrue()
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = cloudCookie.Position
		Unity.Mathematics.float4 float4 = projectionMatrix.c3

		Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()

		Unity.Mathematics.float4 float43 = Unity.Mathematics.math.mul()
		ulong local26 = 0
		System.Boolean local27 = cloudCookie.InvertColors != local26

		if (cloudCookie.WrapMode != constant10)
		    . = 0
		    . = 1065353216
		else
		    . = 1
		      = cloudCookie.
		    ulong local30 = 0
		endif
        
		return local30



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.MoodManagerComponent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local13, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Presentation.CloudCookieSystem.<>GetEntityQuery_ForTransformAndCullCloudShadows_From()
		this.<>TransformAndCullCloudShadows_entityQuery = constant43
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local20 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local20, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 constant53 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TransformAndCullCloudShadows", {'constant53' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TransformAndCullCloudShadows_profilerMarker = intPtr2
		System.Int64 local27 = 1
		Unity.Entities.EntityQueryDesc[] local28 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local28[0] = entityQueryDesc2
		System.Int64 local31 = 3
		Unity.Entities.ComponentType[] local32 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudLight>()
		local32[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CloudCookie>()
		local32[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local32[2] = componentType4
		entityQueryDesc2.All = local32

		[instruction error - managed method being called is null]
		this.<>TransformAndCullCloudLights_entityQuery = constant78
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local43 = 0
		ulong local44 = 0
		System.Int32 constant88 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TransformAndCullCloudLights", {'constant88' (constant value of type System.UInt16)}, local43, local44) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TransformAndCullCloudLights_profilerMarker = intPtr3
		System.Int64 local46 = 1
		Unity.Entities.ComponentType[] local47 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local47[0] = componentType5

		[instruction error - managed method being called is null]
		System.Int64 local50 = 1
		this._SingletonEntityQuery_HybridCameraData_5 = constant94
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local51[0] = componentType6

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_6 = constant103
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.MoodManagerComponent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTransformAndCullCloudShadows_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTransformAndCullCloudLights_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static System.Void Initialize$<>c__DisplayClass_TransformAndCullCloudShadows_RunWithoutJobSystem_00000165$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CloudCookieSystem
	static System.Void Initialize$<>c__DisplayClass_TransformAndCullCloudLights_RunWithoutJobSystem_0000016E$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return


