Type: AnnouncementHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void OnStartRunning()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UICanvasBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void OnDestroy()
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AnnouncementParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.AnnouncementHUDParent _AnnouncementParent2 = this._AnnouncementParent

		    UnityEngine.GameObject gameObject = _AnnouncementParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_AnnouncementParent, local5) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local12 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		    System.Int64 local20 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		    if (constant23 != 0)
                goto INSN_18072B67F
            endif

		    if (local20 != 0)
		        System.UInt32 local23 = local20 - 1
		    endif
            

		    .WriteToDisplayClass()
		endif
        
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent2 = this._AnnouncementParent
		ulong local27 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_AnnouncementParent2, local27) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18072B65D
        endif
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		ulong local30 = 0

		System.Boolean boolean3 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean3 == False)
            goto INSN_18072B269
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas

		System.Boolean boolean4 = .TryGetValue(terrainChunk, local2) //(TKey key, TValue& item)

		if (boolean4 == False)
            goto INSN_18072B269
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.TerrainChunkMetadata componentData2 = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		  = componentData2.
		  = componentData2.

		if (constant57 == 1)
            goto INSN_18072AB79
        endif

		if (constant57 == 4)
            goto INSN_18072AB79
        endif

		if (constant57 != 5)
            goto INSN_18072B269
        endif

		INSN_18072AB79:
		ulong local52 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local58 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		ulong local62 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_18072AC1B
        endif
		 += 8

		INSN_18072AC1B:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(local58, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local2 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local58) //(IntPtr markerPtr)

		if (entityManager2 != 0)
            goto INSN_18072B68A
        endif

		if (local2 == 0)
            goto INSN_18072ACA4
        endif
		System.Int32 -1 = 4294967295

		INSN_18072ACA4:

		.WriteToDisplayClass()

		UnityEngine.GameObject gameObject = .gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != False)
            goto INSN_18072AE88
        endif
		  = activeSelf.
		  = gameObject.

		UnityEngine.GameObject gameObject2 = gameObject.gameObject
		System.Int64 local78 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local78) //(GameObject gameObject, Boolean isActive)
		  = gameObject2.
		  = gameObject2.
		System.Int64 local79 = 1
		StunLocalization.LocalizedKeyValue[] local80 = new StunLocalization.LocalizedKeyValue[1]
		local2 += 1

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local80[0] = constant94
		local80[0] = local83
		System.String format = localizedKeyValue.FloatValue.Format
		local80[0] = format
		System.Type _ValueType = localizedKeyValue._ValueType
		local80[0] = _ValueType

		System.Boolean boolean5 = .Set()

		.Set()
		System.Int64 local91 = 1

		.Evaluate(local53, local91) //(Single t, Boolean invokeEventCallbacks)

		INSN_18072AE88:
		  = boolean5.

		UnityEngine.GameObject gameObject3 = .gameObject
		ulong local95 = 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local95) //(GameObject gameObject, Boolean isActive)
		  = gameObject3.

		UnityEngine.GameObject gameObject4 = gameObject3.gameObject

		System.Boolean activeSelf2 = gameObject4.activeSelf

		if (activeSelf2 != False)
            goto INSN_18072B1FD
        endif
		  = activeSelf2.
		  = gameObject4.

		if ( != 0)
            goto INSN_18072B0B4
        endif
		  = activeSelf2.

		UnityEngine.GameObject gameObject5 = gameObject4.gameObject
		ulong local103 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local103) //(GameObject gameObject, Boolean isActive)
		  = gameObject5.

		UnityEngine.GameObject gameObject6 = gameObject5.gameObject
		System.Int64 local107 = 1

		StunShared.UI.UIHelper.SetActive(gameObject6, local107) //(GameObject gameObject, Boolean isActive)
		  = gameObject6.
		System.Int64 local108 = 1
		StunLocalization.LocalizedKeyValue[] local109 = new StunLocalization.LocalizedKeyValue[1]
		local2 += 1

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local109[0] = constant122
		local109[0] = local112
		System.String format2 = localizedKeyValue2.FloatValue.Format
		local109[0] = format2
		System.Type _ValueType2 = localizedKeyValue2._ValueType
		local109[0] = _ValueType2

		System.Boolean boolean6 = .Set()

		.Set()

		INSN_18072B0B4:

		UnityEngine.GameObject gameObject7 = .gameObject
		ulong local122 = 0

		StunShared.UI.UIHelper.SetActive(gameObject7, local122) //(GameObject gameObject, Boolean isActive)
		  = gameObject7.

		UnityEngine.GameObject gameObject8 = gameObject7.gameObject
		System.Int64 local126 = 1

		StunShared.UI.UIHelper.SetActive(gameObject8, local126) //(GameObject gameObject, Boolean isActive)
		  = gameObject8.
		System.Int64 local127 = 1
		StunLocalization.LocalizedKeyValue[] local128 = new StunLocalization.LocalizedKeyValue[1]
		local2 += 1

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local128[0] = constant138
		local128[0] = local131
		System.String format3 = localizedKeyValue3.FloatValue.Format
		local128[0] = format3
		System.Type _ValueType3 = localizedKeyValue3._ValueType
		local128[0] = _ValueType3

		System.Boolean boolean7 = .Set()

		.Set()

		INSN_18072B1FD:
		  = boolean7.

		UnityEngine.GameObject gameObject9 = .gameObject
		ulong local141 = 0

		StunShared.UI.UIHelper.SetActive(gameObject9, local141) //(GameObject gameObject, Boolean isActive)
		  = gameObject9.

		UnityEngine.GameObject gameObject10 = gameObject9.gameObject
		ulong local145 = 0

		StunShared.UI.UIHelper.SetActive(gameObject10, local145) //(GameObject gameObject, Boolean isActive)
		System.Int64 local147 = 1

		gameObject10.Evaluate(local53, local147) //(Single t, Boolean invokeEventCallbacks)

		INSN_18072B269:

		[instruction error - managed method being called is null]

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()
		local69 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (entityManager2 != 0)
            goto INSN_18072B7DF
        endif

		if (local69 == 0)
            goto INSN_18072B33C
        endif
		System.Int32 local157 = local69 - 1

		INSN_18072B33C:

		[instruction error - managed method being called is null]

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()
		local157 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (entityManager2 != 0)
            goto INSN_18072B7EA
        endif

		if (local157 == 0)
            goto INSN_18072B40F
        endif
		System.Int32 local167 = local157 - 1
		local157 = local167
		if ( == 0x645) local157 = local167

		INSN_18072B40F:

		[instruction error - managed method being called is null]

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()
		local157 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (entityManager2 != 0)
            goto INSN_18072B7F5
        endif

		if (local157 == 0)
            goto INSN_18072B4E2
        endif
		System.Int32 local177 = local157 - 1
		local157 = local177
		if ( == 0x6AF) local157 = local177

		INSN_18072B4E2:

		[instruction error - managed method being called is null]

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()
		local157 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (entityManager2 != 0)
            goto INSN_18072B800
        endif

		if (local157 == 0)
            goto INSN_18072B5B1
        endif
		System.Int32 local187 = local157 - 1
		local157 = local187
		if ( == 0x719) local157 = local187

		INSN_18072B5B1:

		[instruction error - managed method being called is null]

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (entityManager2 != 0)
            goto INSN_18072B80B
        endif

		INSN_18072B65D:
		return

		INSN_18072B67F:

		INSN_18072B68A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Boolean TryGetMapZone(ProjectM.Terrain.MapZoneId inputZoneId, ProjectM.Terrain.MapZoneData& mapZoneId, Unity.Entities.Entity& mapZoneEntity)
		. = 18446744073709551614
		ulong local6 = 0
		System.Int32 108 = 108
		System.Byte zoneIndex = inputZoneId.ZoneIndex
		ulong local9 = 0

		[instruction error - managed method being called is null]
		System.Int32 84 = 84

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local6) //(AnnouncementHUDSystem componentSystem, <>c__DisplayClass7_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryGetMapZone_LambdaJob0_entityQuery = this.<>TryGetMapZone_LambdaJob0_entityQuery
		ulong local18 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryGetMapZone_LambdaJob0_profilerMarker = this.<>TryGetMapZone_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 != 0)
            goto INSN_18072BA20
        endif

		.WriteToDisplayClass(local6) //(<>c__DisplayClass7_0& displayClass)
		return local6

		INSN_18072BA20:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Boolean TryGetZone(ProjectM.Terrain.TerrainManager terrainManager, ProjectM.Terrain.WorldZone& zoneType)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		    Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		    System.Boolean boolean2 = .TryGetValue(terrainChunk, local3) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Terrain.TerrainChunkMetadata componentData2 = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		          = componentData2.
		          = componentData2.
		        zoneType.value__ = 0
		    else
		        ulong local25 = 0
		    endif
            
		    return local25
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void <OnUpdate>b__6_1(Unity.Entities.Entity entity, ProjectM.Network.UnlockProgressionServerEvent& giveProgression)
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent

		_AnnouncementParent.ShowAchievementAnnouncement()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void <OnUpdate>b__6_2(Unity.Entities.Entity entity, ProjectM.Network.LevelUpServerEvent& levelUp)
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent

		_AnnouncementParent.ShowLevelUpAnnouncement()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void <OnUpdate>b__6_3(Unity.Entities.Entity entity, ProjectM.Network.AchievementClaimedServerEvent& achievementClaimed)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)
		    ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent

		    _AnnouncementParent.ShowAchievementAnnouncement()
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void <OnUpdate>b__6_4(Unity.Entities.Entity entity, ProjectM.Network.MapZoneDiscoveredEvent& discEvent)
		System.Int32 84 = 84
		ulong local4 = 0

		if (discEvent.ShowDiscoveredAnnouncement != local4)
		      = discEvent.

		    System.Boolean boolean = this.TryGetMapZone()

		    if (boolean != False)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty == False)
		            ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent

		            _AnnouncementParent.ShowAreaDiscovered()
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_18072BE70
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.String string = StunLocalization.Localization.Get()
		        System.Int32 6 = 6

		        ProjectM.ClientSystemChatUtils.AddLocalMessage(entityManager, string, 6) //(EntityManager entityManager, String message, ServerChatMessageType messageType)
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    .DestroyEntity(entity) //(Entity entity)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void <OnUpdate>b__6_5(Unity.Entities.Entity entity, ProjectM.UI.BasicAnnouncement& announcement)
		ProjectM.UI.AnnouncementHUDParent _AnnouncementParent = this._AnnouncementParent
		StunLocalization.LocalizationKey subHeaderKey = announcement.SubHeaderKey

		_AnnouncementParent.ShowBasicAnnouncement()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant38 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant37

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local14 = 1
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local15[0] = entityQueryDesc2
		System.Int64 local18 = 1
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local19[0] = componentType2
		entityQueryDesc2.All = local19

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant65 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant65' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local32[0] = entityQueryDesc3
		System.Int64 local35 = 1
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UnlockProgressionServerEvent>()
		local36[0] = componentType3
		entityQueryDesc3.All = local36

		[instruction error - managed method being called is null]
		ulong local39 = 0
		ulong local40 = 0
		System.Int32 constant82 = 1
		this.<>OnUpdate_LambdaJob2_entityQuery = constant81

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant82' (constant value of type System.UInt16)}, local39, local40) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		System.Int64 local42 = 1
		Unity.Entities.EntityQueryDesc[] local43 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local43[0] = entityQueryDesc4
		System.Int64 local46 = 1
		Unity.Entities.ComponentType[] local47 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LevelUpServerEvent>()
		local47[0] = componentType4
		entityQueryDesc4.All = local47

		[instruction error - managed method being called is null]
		ulong local50 = 0
		ulong local51 = 0
		System.Int32 constant100 = 1
		this.<>OnUpdate_LambdaJob3_entityQuery = constant99

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant100' (constant value of type System.UInt16)}, local50, local51) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4
		System.Int64 local53 = 1
		Unity.Entities.EntityQueryDesc[] local54 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local54[0] = entityQueryDesc5
		System.Int64 local57 = 1
		Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AchievementClaimedServerEvent>()
		local58[0] = componentType5
		entityQueryDesc5.All = local58

		[instruction error - managed method being called is null]
		ulong local61 = 0
		ulong local62 = 0
		System.Int32 constant118 = 1
		this.<>OnUpdate_LambdaJob4_entityQuery = constant117

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant118' (constant value of type System.UInt16)}, local61, local62) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5
		System.Int64 local64 = 1
		Unity.Entities.EntityQueryDesc[] local65 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local65[0] = entityQueryDesc6
		System.Int64 local68 = 1
		Unity.Entities.ComponentType[] local69 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.MapZoneDiscoveredEvent>()
		local69[0] = componentType6
		entityQueryDesc6.All = local69

		[instruction error - managed method being called is null]
		ulong local72 = 0
		ulong local73 = 0
		System.Int32 constant136 = 1
		this.<>OnUpdate_LambdaJob5_entityQuery = constant135

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant136' (constant value of type System.UInt16)}, local72, local73) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6
		System.Int64 local75 = 1
		Unity.Entities.EntityQueryDesc[] local76 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local76[0] = entityQueryDesc7
		System.Int64 local79 = 1
		Unity.Entities.ComponentType[] local80 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BasicAnnouncement>()
		local80[0] = componentType7
		entityQueryDesc7.All = local80

		[instruction error - managed method being called is null]
		ulong local83 = 0
		ulong local84 = 0
		System.Int32 constant154 = 1
		this.<>OnUpdate_LambdaJob6_entityQuery = constant153

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob6", {'constant154' (constant value of type System.UInt16)}, local83, local84) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob6_profilerMarker = intPtr7
		System.Int64 local86 = 1
		Unity.Entities.EntityQueryDesc[] local87 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local87[0] = entityQueryDesc8
		System.Int64 local90 = 1
		Unity.Entities.ComponentType[] local91 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local91[0] = componentType8
		entityQueryDesc8.All = local91

		[instruction error - managed method being called is null]
		this.<>TryGetMapZone_LambdaJob0_entityQuery = constant171
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local96 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local96, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local100 = 0
		ulong local101 = 0
		System.Int32 constant181 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryGetMapZone_LambdaJob0", {'constant181' (constant value of type System.UInt16)}, local100, local101) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryGetMapZone_LambdaJob0_profilerMarker = intPtr8
		System.Int64 local103 = 1
		Unity.Entities.ComponentType[] local104 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local104[0] = componentType9

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_3 = constant189
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DayNightCycle>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UnlockProgressionServerEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LevelUpServerEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AchievementClaimedServerEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.MapZoneDiscoveredEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob6_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BasicAnnouncement>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryGetMapZone_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000002A9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem
	static System.Void Initialize$<>c__DisplayClass_TryGetMapZone_LambdaJob0_RunWithoutJobSystem_000002D5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


