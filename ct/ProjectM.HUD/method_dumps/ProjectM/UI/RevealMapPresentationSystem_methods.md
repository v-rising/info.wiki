Type: RevealMapPresentationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Void OnCreate()

		System.Boolean boolean = ProjectM.ClientDebugSettingsSystem.TryGetSettings()

		if (boolean != False)
		      = local2.
		    ProjectM.UI.RevealMapPresentationSystem.RevealFullMap = RevealMapPresentationSystem
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	UnityEngine.Texture2D GetRevealTexture()

		if (this._RevealTextureValid != False)
		    UnityEngine.Texture2D _RevealTexture = this._RevealTexture
		    return _RevealTexture
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 96 = 96
		System.Int32 80 = 80
		this._RevealTextureValid = local2

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.CurrentMapZone componentData = .GetComponentData<ProjectM.CurrentMapZone>()
		      = componentData.

		    if ( != local2)

		        ProjectM.Terrain.WorldZone value = .Value
		        System.Int32 local14 = value.value__
		        ulong local15 = 0
		        this._ZoneOverride = local15
		    endif
            

		    System.Boolean boolean2 = this.TryFindZoneEntity()

		    if (boolean2 == False)
                goto INSN_1827491EC
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Terrain.ManagedWorldZoneData>(local2) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1827491EC
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.RevealedMap_Client> buffer = .GetBuffer<ProjectM.Terrain.RevealedMap_Client>()

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    if (nativeArray != 0x10000)
                goto INSN_182749144
            endif
		    ulong local28 = 0

		    System.Boolean boolean4 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		    if (boolean4 != False)
                goto INSN_182748E22
            endif

		    INSN_182748E22:

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.Terrain.ManagedWorldZoneData componentData3 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Terrain.ManagedWorldZoneData>(entityManager5, local2) //(EntityManager manager, Entity entity)
		    Unity.Mathematics.float4x4 projectionMatrix = componentData3.ProjectionMatrix
		    Unity.Mathematics.float4 float4 = componentData3.ProjectionMatrix.c1
		    Unity.Mathematics.float4 float42 = componentData3.ProjectionMatrix.c2
		    Unity.Mathematics.float4 float43 = componentData3.ProjectionMatrix.c3

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 96 = 96

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    ulong local49 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_182748F23
            endif
		     += 8

		    INSN_182748F23:
		    Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    ulong local54 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local2 != 0)
                goto INSN_182749204
            endif

		    .WriteToDisplayClass()

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		    if (boolean5 == False)
                goto INSN_182749045
            endif

		    s_RunWithoutJobSystemDelegateFieldNoBurst.GetObjectData()

		    if (constant90 != 256)
                goto INSN_18274900A
            endif

		    System.Object object = s_RunWithoutJobSystemDelegateFieldNoBurst.Clone()

		    if (object == 256)
                goto INSN_182749045
            endif

		    INSN_18274900A:

		    UnityEngine.Object.Destroy()

		    INSN_182749045:

		    System.Boolean boolean6 = UnityEngine.Object.op_Equality()

		    if (boolean6 == False)
                goto INSN_1827490F1
            endif
		    UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		    texture2D..ctor()
		    System.Int32 1 = 1

		    texture2D.wrapMode = 1

		    texture2D.name = "MapRevealTexture"

		    INSN_1827490F1:

		    texture2D.SetPixelData<System.Byte>()

		    texture2D.Apply()
		    . = 1

		    INSN_182749144:

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return

		INSN_182749204:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Void SetZoneOverride(ProjectM.Terrain.WorldZone zoneOverride)
		System.Int32 local2 = zoneOverride.value__

		..ctor(local2) //(T value)
		this._ZoneOverride = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Boolean TryFindZoneEntity(ProjectM.Terrain.TerrainChunk currentChunk, ProjectM.Terrain.WorldZone zoneType, Unity.Entities.Entity& zoneEntity)
		System.Int32 local5 = zoneType.value__
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local11 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindMapZone_entityQuery = this.<>FindMapZone_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindMapZone_profilerMarker = this.<>FindMapZone_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone>(local11, <>FindMapZone_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		if (constant15 != 0)
            goto INSN_182749449
        endif

		[instruction error - managed method being called is null]
		ulong local22 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return <>c__DisplayClass_FindMapZone

		INSN_182749449:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant23 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant23' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local11 = 1
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local12[0] = entityQueryDesc
		System.Int64 local15 = 1
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local16[0] = componentType
		entityQueryDesc.All = local16

		[instruction error - managed method being called is null]
		this.<>FindMapZone_entityQuery = constant42
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local21 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local21, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant52 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindMapZone", {'constant52' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindMapZone_profilerMarker = intPtr2
		System.Int64 local28 = 1
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local29[0] = componentType2

		[instruction error - managed method being called is null]
		System.Int64 local32 = 1
		this._SingletonEntityQuery_LocalUser_32 = constant58
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local33[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_33 = constant67
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindMapZone_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F6C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem
	static System.Void Initialize$<>c__DisplayClass_FindMapZone_RunWithoutJobSystem_00000F73$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


