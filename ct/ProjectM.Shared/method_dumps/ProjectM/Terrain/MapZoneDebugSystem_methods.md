Type: MapZoneDebugSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Terrain.MapZoneDebugEnabled>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 84 = 84

		ProjectM.Terrain.MapZoneDebugEnabled singleton = .GetSingleton<ProjectM.Terrain.MapZoneDebugEnabled>()

		if (singleton != 0)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		    if (boolean != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		          = component.

		        Unity.Entities.Entity mapZoneForWorldPos = this.GetMapZoneForWorldPos(this, local1) //(float2 worldPos, MapZoneId& mapZoneId)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = this.Exists(mapZoneForWorldPos) //(Entity entity)

		        if (boolean2 == False)
		        else
		            ulong local14 = 0

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.Terrain.MapZoneData componentData = this.GetComponentData<ProjectM.Terrain.MapZoneData>(local14) //(Entity entity)
		              = componentData.
		              = componentData.
		              = componentData.

		            System.Boolean isEmpty = .IsEmpty

		            if (isEmpty != False)
		            else

		                System.String string = StunLocalization.Localization.Get()
		            endif
                    

		            System.String string2 = System.String.Format("Player is in map zone {0} ({1})", string, string) //(String format, Object arg0, Object arg1)
		        endif
                

		        UnityEngine.Debug.Log(string2) //(Object message)
		    endif
            

		    if (singleton == 0)
                goto INSN_182594B7C
            endif

		    this.DrawMapZones()

		    INSN_182594B7C:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	Unity.Entities.Entity GetMapZoneForWorldPos(Unity.Mathematics.float2 worldPos, ProjectM.Terrain.MapZoneId& mapZoneId)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local6 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetMapZoneForWorldPos_LambdaJob0_entityQuery = this.<>GetMapZoneForWorldPos_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetMapZoneForWorldPos_LambdaJob0_profilerMarker = this.<>GetMapZoneForWorldPos_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0>(local9, <>GetMapZoneForWorldPos_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (<>GetMapZoneForWorldPos_LambdaJob0_entityQuery != 0)
            goto INSN_182594287
        endif

		.WriteToDisplayClass()
		return local3

		INSN_182594287:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	System.Void DrawMapZones()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(MapZoneDebugSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DrawMapZones_LambdaJob0_entityQuery = this.<>DrawMapZones_LambdaJob0_entityQuery
		ulong local9 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DrawMapZones_LambdaJob0_profilerMarker = this.<>DrawMapZones_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0>(local5, <>DrawMapZones_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant13 != 0)
            goto INSN_1825940A0
        endif
		return

		INSN_1825940A0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetMapZoneForWorldPos_LambdaJob0_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetMapZoneForWorldPos_LambdaJob0", {'constant45' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetMapZoneForWorldPos_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local25[1] = componentType4
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>DrawMapZones_LambdaJob0_entityQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant77 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DrawMapZones_LambdaJob0", {'constant77' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DrawMapZones_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local38 = 1
		Unity.Entities.ComponentType[] local39 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneDebugEnabled>()
		local39[0] = componentType5

		[instruction error - managed method being called is null]
		System.Int64 local42 = 1
		this._SingletonEntityQuery_MapZoneDebugEnabled_6 = constant83
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local43[0] = componentType6

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_7 = constant92
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetMapZoneForWorldPos_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDrawMapZones_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	static System.Void Initialize$<>c__DisplayClass_GetMapZoneForWorldPos_LambdaJob0_RunWithoutJobSystem_00000F72$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem
	static System.Void Initialize$<>c__DisplayClass_DrawMapZones_LambdaJob0_RunWithoutJobSystem_00000F79$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


