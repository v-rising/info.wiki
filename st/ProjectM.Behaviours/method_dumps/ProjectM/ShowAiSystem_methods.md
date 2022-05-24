Type: ShowAiSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.ShowAi>()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.AiDebugTarget>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._AiDebugTargetQuery = constant14
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 112 = 112
		System.Int32 104 = 104
		ulong local5 = 0
		System.Int32 104 = 104
		ulong local7 = 0
		System.Int32 104 = 104
		ulong local9 = 0
		ulong local11 = 0

		ProjectM.ShowAi singleton = .GetSingleton<ProjectM.ShowAi>()
		System.Boolean drawState = singleton.DrawState

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Pathfinding.PathBuffer>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Pathfinding.UnsmoothedPathBuffer>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()

		System.Single playerRangeFactor = this.GetPlayerRangeFactor()

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)

		    ProjectM.DayNightCycle singleton2 = .GetSingleton<ProjectM.DayNightCycle>()
		    System.Single dayNightCycleStartTime = singleton2.DayNightCycleStartTime
		    System.Single morningMoodTransitionDurationBeforeSunrise = singleton2.MorningMoodTransitionDurationBeforeSunrise
		    System.Single morningShadowTransitionDurationBeforeSunrise = singleton2.MorningShadowTransitionDurationBeforeSunrise
		    System.Single durationBeforeSunDamageAfterSunrise = singleton2.DurationBeforeSunDamageAfterSunrise
		    System.Int32 bloodMoonFrequency_Min = singleton2.BloodMoonFrequency_Min
		    ProjectM.DayTimeSpan dayTimeSpan = singleton2.DayTimeSpan
		    System.Int32 ambientBiome = singleton2.AmbientBiome

		    ProjectM.TimeOfDay timeOfDay = .TimeOfDay
		endif
        

		System.Int32 int32 = .CalculateEntityCount()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant79 != 0)
            goto INSN_180B68CBD
        endif

		if (local48 == 0)
            goto INSN_180B67FFD
        endif
		System.UInt32 local50 = local48 - 1

		INSN_180B67FFD:

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_180B68232
        endif

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant96 != 0)
            goto INSN_180B68CC8
        endif

		if (local50 == 0)
            goto INSN_180B680F7
        endif
		System.UInt32 local60 = local50 - 1
		local50 = local60
		if ( == 434) local50 = local60

		INSN_180B680F7:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local63 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(local63, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local63) //(IntPtr markerPtr)

		if (constant110 != 0)
            goto INSN_180B68CD3
        endif

		if (local50 == 0)
            goto INSN_180B6821D
        endif
		System.UInt32 local70 = local50 - 1
		local50 = local70
		if ( == 558) local50 = local70

		INSN_180B6821D:

		[instruction error - managed method being called is null]

		INSN_180B68232:

		if ( == 0)
            goto INSN_180B68332
        endif

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant127 != 0)
            goto INSN_180B68CDE
        endif

		if (local50 == 0)
            goto INSN_180B6831D
        endif
		System.UInt32 local80 = local50 - 1
		local50 = local80
		if ( == 701) local50 = local80

		INSN_180B6831D:

		[instruction error - managed method being called is null]

		INSN_180B68332:

		if ( == 0)
            goto INSN_180B6845C
        endif

		[instruction error - managed method being called is null]
		ulong local83 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>(local83, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst5) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local83) //(IntPtr markerPtr)

		if (constant142 != 0)
            goto INSN_180B68CE9
        endif

		if (local50 == 0)
            goto INSN_180B68447
        endif
		System.UInt32 local90 = local50 - 1
		local50 = local90
		if ( == 844) local50 = local90

		INSN_180B68447:

		[instruction error - managed method being called is null]

		INSN_180B6845C:

		if ( == 0)
            goto INSN_180B68576
        endif

		[instruction error - managed method being called is null]
		ulong local93 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>(local93, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst6) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local93) //(IntPtr markerPtr)

		if (constant157 != 0)
            goto INSN_180B68CF4
        endif

		if (local50 == 0)
            goto INSN_180B68561
        endif
		System.UInt32 local100 = local50 - 1
		local50 = local100
		if ( == 987) local50 = local100

		INSN_180B68561:

		[instruction error - managed method being called is null]

		INSN_180B68576:

		if ( == 0)
            goto INSN_180B686A0
        endif

		[instruction error - managed method being called is null]
		ulong local103 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6>(local103, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst7) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local103) //(IntPtr markerPtr)

		if (constant172 != 0)
            goto INSN_180B68CFF
        endif

		if (local50 == 0)
            goto INSN_180B6868B
        endif
		System.UInt32 local110 = local50 - 1
		local50 = local110
		if ( == 0x46A) local50 = local110

		INSN_180B6868B:

		[instruction error - managed method being called is null]

		INSN_180B686A0:

		if ( == 0)
            goto INSN_180B6899D
        endif

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>()
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant189 != 0)
            goto INSN_180B68D0A
        endif

		if (local50 == 0)
            goto INSN_180B6878E
        endif
		System.UInt32 local120 = local50 - 1
		local50 = local120
		if ( == 0x4F8) local50 = local120

		INSN_180B6878E:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local123 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst9 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8>(local123, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst9) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local123) //(IntPtr markerPtr)

		if (constant202 != 0)
            goto INSN_180B68D15
        endif

		if (local50 == 0)
            goto INSN_180B68888
        endif
		System.UInt32 local130 = local50 - 1
		local50 = local130
		if ( == 0x575) local50 = local130

		INSN_180B68888:

		[instruction error - managed method being called is null]
		ulong local132 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst10 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9>(local132, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst10) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local132) //(IntPtr markerPtr)

		if (constant213 != 0)
            goto INSN_180B68D20
        endif

		if (local50 == 0)
            goto INSN_180B6899D
        endif
		System.UInt32 local139 = local50 - 1
		local50 = local139
		if ( == 0x5E5) local50 = local139

		INSN_180B6899D:

		if ( == 0)
            goto INSN_180B68C9B
        endif

		Unity.Entities.World world = .World

		ProjectM.Network.UserActivityGridSystem existingSystem = world.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()

		ProjectM.Network.UserActivityGrid userActivityGrid = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = userActivityGrid.BitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = userActivityGrid.UserPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = userActivityGrid.UserEntityFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = userActivityGrid.ControlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = userActivityGrid.Offset
		ulong local156 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		[instruction error - managed method being called is null]
		ulong local158 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst11 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10>(local158, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst11) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local50 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local158) //(IntPtr markerPtr)

		if (constant236 != 0)
            goto INSN_180B68D2B
        endif

		if (local50 == 0)
            goto INSN_180B68BA8
        endif
		System.UInt32 local165 = local50 - 1
		local50 = local165
		if ( == 0x6B0) local50 = local165

		INSN_180B68BA8:

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst12 = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant250 != 0)
            goto INSN_180B68D36
        endif

		.WriteToDisplayClass()

		.Dispose()

		INSN_180B68C9B:
		return
		throw new System.NullReferenceException()

		INSN_180B68CBD:

		INSN_180B68CC8:

		INSN_180B68CD3:

		INSN_180B68CDE:

		INSN_180B68CE9:

		INSN_180B68CF4:

		INSN_180B68CFF:

		INSN_180B68D0A:

		INSN_180B68D15:

		INSN_180B68D20:

		INSN_180B68D2B:

		INSN_180B68D36:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Boolean Skip(Unity.Entities.Entity entity)

		System.Int32 int32 = .CalculateEntityCount()
		ulong local4 = 0
		return local4

		System.Boolean boolean = base.HasComponent<ProjectM.Behaviours.AiDebugTarget>()
		System.Boolean local6 = boolean == False
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Single GetPlayerRangeFactor()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetPlayerRangeFactor_LambdaJob0_entityQuery = this.<>GetPlayerRangeFactor_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_GetPlayerRangeFactor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetPlayerRangeFactor_LambdaJob0_profilerMarker = this.<>GetPlayerRangeFactor_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_GetPlayerRangeFactor_LambdaJob0>(local7, <>GetPlayerRangeFactor_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (<>c__DisplayClass_GetPlayerRangeFactor_LambdaJob0 != 0)
		    else

		        ProjectM.Aggroable component = .GetComponent<ProjectM.Aggroable>()
		        System.UInt16 _Identifier = component.AggroFactor._Identifier

		        [instruction error - managed method being called is null]
		    endif
            
		    return 
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static System.Void DrawLine(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, UnityEngine.Color color)
		System.Single single = start.z

		[instruction error - managed method being called is null]
		  = single.
		System.Single single2 = end.z

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static System.Void DrawPoint(Unity.Mathematics.float3 pos, UnityEngine.Color color)



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static System.Void DrawPath(Unity.Mathematics.float3 agentPos, System.Single agentRadius, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> path, UnityEngine.Color color)

		System.Int32 length = path.Length
		System.Int32 local5 = length - 1

		ProjectM.Pathfinding.PathBuffer item = path.Item

		Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()
		System.Single single = agentPos.z

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single2 = float3.z
		System.Single single3 = agentPos.z

		[instruction error - managed method being called is null]
		  = single3.

		[instruction error - managed method being called is null]
		  = single3.
		ulong local16 = 0

		UnityEngine.Debug.DrawLine()
		System.Int32 1 = 1

		System.Int32 length2 = path.Length

		if (length2 > 1)
		    System.Single single4 = agentPos.z

		    ProjectM.Pathfinding.PathBuffer item2 = path.Item

		    Unity.Mathematics.float2 float22 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		    Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		    System.Single single5 = float32.z

		    ProjectM.Pathfinding.PathBuffer item3 = path.Item

		    Unity.Mathematics.float2 float23 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		    Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()
		    System.Single single6 = float33.z

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    UnityEngine.Debug.DrawLine()
		     += 1

		    System.Int32 length3 = path.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static System.Void DrawUnsmoothedPath(System.Single agentRadius, System.Single agentY, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> unsmoothedPath, UnityEngine.Color color)

		System.Int32 length = unsmoothedPath.Length

		if (length > 1)
		    ulong local5 = 0

		    ProjectM.Pathfinding.UnsmoothedPathBuffer item = unsmoothedPath.Item
		    agentY = agentRadius

		    Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		    System.Single single = float3.z

		    ProjectM.Pathfinding.UnsmoothedPathBuffer item2 = unsmoothedPath.Item
		    agentY = agentRadius

		    Unity.Mathematics.float2 float22 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		    Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		    System.Single single2 = float32.z

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    UnityEngine.Debug.DrawLine()
		     += 1

		    System.Int32 length2 = unsmoothedPath.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant53 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant53' (constant value of type System.UInt16)}, local7, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		System.Int32 constant61 = 1
		ulong local16 = 0
		ulong local17 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant61' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob2_From()
		this.<>OnUpdate_LambdaJob2_entityQuery = constant63
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		System.Int32 constant69 = 1
		ulong local24 = 0
		ulong local25 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant69' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob3_From()
		this.<>OnUpdate_LambdaJob3_entityQuery = constant71
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant77 = 1
		ulong local32 = 0
		ulong local33 = 0

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant77' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob4_From()
		this.<>OnUpdate_LambdaJob4_entityQuery = constant79
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		System.Int32 constant85 = 1
		ulong local40 = 0
		ulong local41 = 0

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant85' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5
		Unity.Entities.EntityQueryDesc[] local43 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local43[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local46 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertBuffer>()
		local46[0] = componentType
		entityQueryDesc.All = local46
		Unity.Entities.ComponentType[] local48 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local48[0] = componentType2
		entityQueryDesc.None = local48

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob5_entityQuery = constant109
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local53 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local53, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant115 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant115' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6

		Unity.Entities.EntityQuery entityQuery6 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob6_From()
		this.<>OnUpdate_LambdaJob6_entityQuery = constant117
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local61 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local61, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local62 = 0
		ulong local63 = 0
		System.Int32 constant123 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob6", {'constant123' (constant value of type System.UInt16)}, local62, local63) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob6_profilerMarker = intPtr7

		Unity.Entities.EntityQuery entityQuery7 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob7_From()
		this.<>OnUpdate_LambdaJob7_entityQuery = constant125
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local69 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local69, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local70 = 0
		ulong local71 = 0
		System.Int32 constant130 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob7", {'constant130' (constant value of type System.UInt16)}, local70, local71) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob7_profilerMarker = intPtr8
		Unity.Entities.EntityQueryDesc[] local73 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local73[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local76 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WaypointTargetBufferEntry>()
		local76[0] = componentType3
		entityQueryDesc2.All = local76

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob8_entityQuery = constant149
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local81 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local81, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local82 = 0
		ulong local83 = 0
		System.Int32 constant155 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob8", {'constant155' (constant value of type System.UInt16)}, local82, local83) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob8_profilerMarker = intPtr9

		Unity.Entities.EntityQuery entityQuery8 = ProjectM.ShowAiSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob9_From()
		this.<>OnUpdate_LambdaJob9_entityQuery = constant157
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local89 = 0

		jobChunkRunWithoutJobSystemDelegate10..ctor(local89, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local90 = 0
		ulong local91 = 0
		System.Int32 constant163 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob9", {'constant163' (constant value of type System.UInt16)}, local90, local91) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob9_profilerMarker = intPtr10
		Unity.Entities.EntityQueryDesc[] local93 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local93[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local96 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local96[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local96[1] = componentType5
		entityQueryDesc3.All = local96

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob10_entityQuery = constant184
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local102 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local102, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		ulong local103 = 0
		ulong local104 = 0
		System.Int32 constant190 = 1

		System.IntPtr intPtr11 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob10", {'constant190' (constant value of type System.UInt16)}, local103, local104) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob10_profilerMarker = intPtr11
		Unity.Entities.EntityQueryDesc[] local106 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local106[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local109 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local109[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPrioritization_State>()
		local109[1] = componentType7
		entityQueryDesc4.All = local109

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob11_entityQuery = constant211
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local115 = 0

		jobChunkRunWithoutJobSystemDelegate12..ctor(local115, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local116 = 0
		ulong local117 = 0
		System.Int32 constant217 = 1

		System.IntPtr intPtr12 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob11", {'constant217' (constant value of type System.UInt16)}, local116, local117) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob11_profilerMarker = intPtr12
		Unity.Entities.EntityQueryDesc[] local119 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local119[0] = entityQueryDesc5
		Unity.Entities.ComponentType[] local122 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local122[0] = componentType8
		entityQueryDesc5.All = local122

		[instruction error - managed method being called is null]
		this.<>GetPlayerRangeFactor_LambdaJob0_entityQuery = constant235
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local127 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local127, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_GetPlayerRangeFactor_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		ulong local128 = 0
		ulong local129 = 0
		System.Int32 constant241 = 1

		System.IntPtr intPtr13 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetPlayerRangeFactor_LambdaJob0", {'constant241' (constant value of type System.UInt16)}, local128, local129) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetPlayerRangeFactor_LambdaJob0_profilerMarker = intPtr13
		Unity.Entities.ComponentType[] local131 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowAi>()
		local131[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ShowAi_6 = constant248
		Unity.Entities.ComponentType[] local134 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local134[0] = componentType10

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_7 = constant256
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.UnsmoothedPathBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiDebugDraw>()
		local4[4] = componentType5
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType6
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAggroByVicinity>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroModifiers>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[4] = componentType5
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType6
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAlertByVicinity>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertModifiers>()
		local4[4] = componentType5
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType6
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroBuffer>()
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

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertBuffer>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob6_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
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

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob7_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FormationOffsetBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob8_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WaypointTargetBufferEntry>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob9_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MovePatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FormationOffsetBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob10_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob11_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPrioritization_State>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetPlayerRangeFactor_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


