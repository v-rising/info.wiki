Type: <>c__DisplayClass_HandleTeleportationRequest


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TeleportationRequest& teleportationRequest)
		ProjectM.PrefabGUID customTravelBuffPrefab = teleportationRequest.CustomTravelBuffPrefab
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local7 = 0
		System.Int32 local8 = customTravelBuffPrefab.GuidHash

		[instruction error - managed method being called is null]

		if (local5 == 0)
		else
		    ProjectM.PrefabGUID customTravelBuffPrefab2 = teleportationRequest.CustomTravelBuffPrefab
		endif
        

		System.Boolean boolean = .TryGetValue(customTravelBuffPrefab2, local7) //(TKey key, TValue& item)

		if (boolean == False)
            goto INSN_181C462CB
        endif

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 != False)
            goto INSN_181C457A8
        endif

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_181C462C3
        endif

		INSN_181C457A8:

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_181C462BB
        endif

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_181C462B3
        endif

		T item = .Item
		  = .

		T item2 = .Item
		  = .
		ProjectM.TeleportationType teleportationType = teleportationRequest.TeleportationType

		if (teleportationType == 0)
            goto INSN_181C45F02
        endif

		if (teleportationType == 2)
            goto INSN_181C45B26
        endif

		if (teleportationType == 1)
            goto INSN_181C4591D
        endif

		if (teleportationType != 3)
            goto INSN_181C4614F
        endif
		Unity.Entities.Entity toTarget = teleportationRequest.ToTarget

		System.Boolean boolean6 = .HasComponent(toTarget) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181C458EC
        endif

		T item3 = .Item
		  = .

		INSN_181C458EC:

		UnityEngine.Debug.LogError("TeleportationRequest Debug_To_Entity - ToTarget did not have Translation!") //(Object message)

		INSN_181C4591D:
		Unity.Entities.Entity fromTarget = teleportationRequest.FromTarget
		Unity.Entities.Entity toTarget2 = teleportationRequest.ToTarget

		System.Boolean boolean7 = .HasComponent(fromTarget) //(Entity entity)

		System.Boolean boolean8 = .HasComponent(fromTarget) //(Entity entity)

		System.Boolean boolean9 = .HasComponent(fromTarget) //(Entity entity)

		if (boolean9 == False)
            goto INSN_181C4629B
        endif

		System.Boolean boolean10 = .HasComponent(toTarget2) //(Entity entity)

		if (boolean10 != False)
            goto INSN_181C459C5
        endif

		System.Boolean boolean11 = .HasComponent(toTarget2) //(Entity entity)

		if (boolean11 == False)
            goto INSN_181C4629B
        endif

		INSN_181C459C5:

		if (teleportationRequest.EnableCheatChecks == False)
            goto INSN_181C45A3D
        endif

		T item4 = .Item
		  = .

		INSN_181C45A3D:

		T item5 = .Item
		  = .

		T item6 = .Item

		..ctor()

		Unity.Mathematics.float3 eulerAngles = quaternionextensions.GetEulerAngles()
		System.Single single = eulerAngles.z

		..ctor()

		System.Boolean boolean12 = .HasComponent()

		if (boolean12 == False)
            goto INSN_181C4614B
        endif

		.set_Item()

		INSN_181C45B26:

		if (teleportationRequest.EnableCheatChecks == False)
            goto INSN_181C45BC4
        endif
		Unity.Entities.Entity fromTarget2 = teleportationRequest.FromTarget

		System.Boolean boolean13 = .HasComponent(fromTarget2) //(Entity entity)

		if (boolean13 == False)
            goto INSN_181C4629B
        endif

		T item7 = .Item
		  = .

		INSN_181C45BC4:

		System.Boolean boolean14 = .HasComponent()

		if (boolean14 == False)
            goto INSN_181C45D84
        endif

		ProjectM.ReturnToNetherWaypoint item8 = .Item

		System.Boolean boolean15 = .HasComponent()

		if (boolean15 == False)
            goto INSN_181C45D55
        endif

		System.Boolean boolean16 = .HasComponent()

		if (boolean16 == False)
            goto INSN_181C45D55
        endif

		T item9 = .Item
		  = .

		System.Boolean isAllies = .IsAllies()

		if (isAllies == False)
            goto INSN_181C45D55
        endif

		T item10 = .Item
		  = .

		..ctor()

		T item11 = .Item

		Unity.Mathematics.float3 eulerAngles2 = quaternionextensions.GetEulerAngles()
		System.Single single2 = eulerAngles2.z

		..ctor()

		INSN_181C45D55:
		ulong local52 = 0

		[instruction error - managed method being called is null]

		.set_Item()

		INSN_181C45D84:

		System.String string = System.String.Format("Entity {0},{1} attempted to teleport back to CastleWaypoint without having a ReturnToNetherWaypoint component", single2, single2) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181C4614B
        endif

		System.Int32 length2 = .Length
		Unity.Mathematics.Random random = this.random
		System.UInt32 local59 = random.state
		System.Int32 local60 = length2 * random
		this.random = local59

		T item12 = local59.Item
		  = .
		  = .
		  = .
		  = .

		local59..ctor()

		Unity.Mathematics.float3 eulerAngles3 = quaternionextensions.GetEulerAngles()
		System.Single single3 = eulerAngles3.z

		..ctor()

		INSN_181C45F02:
		Unity.Entities.Entity fromTarget3 = teleportationRequest.FromTarget

		System.Boolean boolean17 = .HasComponent(fromTarget3) //(Entity entity)

		if (boolean17 == False)
            goto INSN_181C4629B
        endif

		if (teleportationRequest.EnableCheatChecks == False)
            goto INSN_181C45F9C
        endif

		T item13 = .Item
		  = .

		INSN_181C45F9C:

		T item14 = .Item
		  = .
		  = .

		System.Boolean boolean18 = .TryGetValue()

		if (boolean18 == False)
            goto INSN_181C4614B
        endif

		T item15 = .Item
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean19 = .HasComponent()

		if (boolean19 == False)
            goto INSN_181C4614B
        endif

		[instruction error - managed method being called is null]
		  = boolean19.

		Unity.Mathematics.float3 eulerAngles4 = quaternionextensions.GetEulerAngles()
		System.Single single4 = eulerAngles4.z

		..ctor()

		..ctor()

		INSN_181C4614B:

		INSN_181C4614F:
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		Unity.Entities.LookupCache m_Cache = this.getTranslation.m_Cache
		  = this.

		Unity.Collections.NativeList`1<ProjectM.TeleportationRequestSystem/TeleportTarget> targetAndFollowers = ProjectM.TeleportationRequestSystem.GetTargetAndFollowers()

		T value = .Value
		  = .

		ProjectM.TeleportationRequestSystem.TeleportTargetsToPosition()

		INSN_181C4629B:

		INSN_181C462B3:

		INSN_181C462BB:

		INSN_181C462C3:

		INSN_181C462CB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void ReadFromDisplayClass(ProjectM.TeleportationRequestSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		Unity.Entities.LookupCache m_Cache = displayClass.getTravelBuff.m_Cache
		this.defaultTravelBuff = constant1
		this.prefabMap = prefabMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> getTravelBuff = displayClass.getTravelBuff
		this.getTravelBuff = getTravelBuff
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TeleportBuff> getTeleportBuff = displayClass.getTeleportBuff
		this.getTravelBuff.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getTeleportBuff.m_Cache
		this.getTeleportBuff = getTeleportBuff
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getTeleportBuff.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> allChunkPortals = displayClass.allChunkPortals
		this.getTranslation.m_Cache = m_Cache3
		this.allChunkPortals = allChunkPortals
		this.teamChecker = allChunkPortals
		this.teamChecker = m_Cache3
		this.teamChecker = allChunkPortals
		this.teamChecker = m_Cache3
		this.teamChecker = allChunkPortals
		this.teamChecker = m_Cache3
		this.teamChecker = allChunkPortals
		this.teamChecker = m_Cache3
		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> netherSpawnPositions = displayClass.netherSpawnPositions
		Unity.Mathematics.Random random = displayClass.random
		  = displayClass.
		this.random = random
		this.netherSpawnPositions = netherSpawnPositions
		Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> getFollowers = displayClass.getFollowers
		this.getFollowers = getFollowers
		this. = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getDead.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = displayClass.getDead
		this.getDead = getDead
		this.getDead.m_Cache = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = m_Cache4
		this.getBuffComponentFuncs = getDead
		this.getBuffComponentFuncs = constant3
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void WriteToDisplayClass(ProjectM.TeleportationRequestSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		Unity.Entities.LookupCache m_Cache = this.getTravelBuff.m_Cache
		displayClass.defaultTravelBuff = constant1
		displayClass.prefabMap = prefabMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> getTravelBuff = this.getTravelBuff
		displayClass.getTravelBuff = getTravelBuff
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TeleportBuff> getTeleportBuff = this.getTeleportBuff
		displayClass.getTravelBuff.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getTeleportBuff.m_Cache
		displayClass.getTeleportBuff = getTeleportBuff
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getTeleportBuff.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> allChunkPortals = this.allChunkPortals
		displayClass.getTranslation.m_Cache = m_Cache3
		displayClass.allChunkPortals = allChunkPortals
		displayClass.teamChecker = allChunkPortals
		displayClass.teamChecker = m_Cache3
		displayClass.teamChecker = allChunkPortals
		displayClass.teamChecker = m_Cache3
		displayClass.teamChecker = allChunkPortals
		displayClass.teamChecker = m_Cache3
		displayClass.teamChecker = allChunkPortals
		displayClass.teamChecker = m_Cache3
		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> netherSpawnPositions = this.netherSpawnPositions
		Unity.Mathematics.Random random = this.random
		  = this.
		displayClass.random = random
		displayClass.netherSpawnPositions = netherSpawnPositions
		Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer> getFollowers = this.getFollowers
		displayClass.getFollowers = getFollowers
		displayClass. = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getDead.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = this.getDead
		displayClass.getDead = getDead
		displayClass.getDead.m_Cache = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = m_Cache4
		displayClass.getBuffComponentFuncs = getDead
		displayClass.getBuffComponentFuncs = constant3
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TeleportationRequest teleportationRequest = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	System.Void ScheduleTimeInitialize(ProjectM.TeleportationRequestSystem componentSystem, ProjectM.TeleportationRequestSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportationRequestSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant19
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant23
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkPortal> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ChunkPortal>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ChunkPortal_2 = constant27
		this._ComponentDataFromEntity_ChunkPortal_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.ChunkWaypoint>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_ChunkWaypoint_3 = constant30
		this._ComponentDataFromEntity_ChunkWaypoint_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ReturnToNetherWaypoint> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.ReturnToNetherWaypoint>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_ReturnToNetherWaypoint_4 = constant34
		this._ComponentDataFromEntity_ReturnToNetherWaypoint_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant38
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleWaypoint> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.CastleWaypoint>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_CastleWaypoint_6 = constant42
		this._ComponentDataFromEntity_CastleWaypoint_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StartGraveyardExitWaypoint> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.StartGraveyardExitWaypoint>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_StartGraveyardExitWaypoint_7 = constant44
		this._ComponentDataFromEntity_StartGraveyardExitWaypoint_7.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest/ProjectM.RunWithoutJobSystem_00000E66$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest <>c__DisplayClass_HandleTeleportationRequest = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest>()
		return


