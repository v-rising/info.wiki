Type: <>c__DisplayClass_DoMovement


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.Velocity& velocity, ProjectM.MoveVelocity& moveVelocity, ProjectM.Movement& movement, Unity.Transforms.Rotation& rotation, ProjectM.EntityInput& input, ProjectM.Network.NetworkInterpolated_Shared& networkInterpolatedShared)
		ulong local11 = 0
		System.Int32 80 = 80

		if (constant21 == local11)

		    if ( == local11)
                goto INSN_18202ED7B
            endif
		endif
        

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_18202E59A
        endif

		ProjectM.PrefabGUID item = .Item
		System.Int32 local17 = item.GuidHash

		INSN_18202E59A:

		System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18202E66B
        endif

		T item2 = .Item
		  = .

		System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean4 == False)
            goto INSN_18202E665
        endif
		System.Boolean local25 = boolean4 != False

		INSN_18202E665:

		INSN_18202E66B:

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_18202E6FD
        endif

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		INSN_18202E6FD:

		System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		if (boolean7 == False)
            goto INSN_18202E76E
        endif

		T item4 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		INSN_18202E76E:
		System.Int32 108 = 108
		ulong local33 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		if (boolean8 != False)
            goto INSN_18202E869
        endif

		INSN_18202E869:

		T item5 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (boolean8 != False)
            goto INSN_18202E955
        endif

		INSN_18202E955:

		if (boolean8 != False)
            goto INSN_18202E96A
        endif

		INSN_18202E96A:

		if (boolean8 == False)
            goto INSN_18202E97D
        endif

		INSN_18202E97D:

		if (1 != 0)
            goto INSN_18202E989
        endif

		if (1 != 0)
            goto INSN_18202E989
        endif

		if (1 == 0)
            goto INSN_18202E99F
        endif

		INSN_18202E989:

		INSN_18202E99F:
		Unity.Entities.EntityManager entityManager = this.entityManager

		if (constant63 != local11)
            goto INSN_18202E9E1
        endif

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Client>()

		INSN_18202E9E1:

		System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Shared>()

		System.Boolean isCasting = local11.IsCasting()

		[instruction error - managed method being called is null]

		System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)
		  = translation.
		ulong local51 = 0
		System.Int32 9 = 9

		ProjectM.DebugHelper.LogIfNaN()
		System.Single deltaTime = this.deltaTime

		ProjectM.Network.CommandUtility.DoMovement()
		  = translation.

		ProjectM.DebugHelper.LogIfNaN()

		INSN_18202ED7B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void ReadFromDisplayClass(ProjectM.MoveEntitySystem/<>c__DisplayClass7_0& displayClass)
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.isServer = constant1
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.curveCollection = curveCollection
		this.entityManager = entityManager
		System.Double serverTime = displayClass.serverTime
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.serverTime = serverTime
		System.Single deltaTime = displayClass.deltaTime
		this.teamChecker = teamChecker
		this.deltaTime = deltaTime
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		this. = collisionWorld
		  = deltaTime.
		this.isServer = constant2
		  = deltaTime.
		this.serverTime = collisionWorld
		  = deltaTime.
		this. = constant2
		  = deltaTime.
		this.teamChecker._EntityManager = collisionWorld
		  = deltaTime.
		this.teamChecker._TeamsChecked.m_DeprecatedAllocator = constant2
		  = deltaTime.
		this.collisionWorld = collisionWorld
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.collisionWorld.Broadphase = constant2
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = displayClass.getDead
		this.getTranslation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getDead.m_Cache
		this.getDead = getDead
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger = displayClass.getMoveStopTrigger
		this.getDead.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getMoveStopTrigger.m_Cache
		this.getMoveStopTrigger = getMoveStopTrigger
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = displayClass.getEntityCategory
		this.getMoveStopTrigger.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getEntityCategory.m_Cache
		this.getEntityCategory = getEntityCategory
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = displayClass.getDynamicCollision
		this.getEntityCategory.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = displayClass.getDynamicCollision.m_Cache
		this.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = displayClass.getImmaterial
		this.getDynamicCollision.m_Cache = m_Cache5
		Unity.Entities.LookupCache m_Cache6 = displayClass.getImmaterial.m_Cache
		this.getImmaterial = getImmaterial
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> moveStopHits = displayClass.moveStopHits
		this.getImmaterial.m_Cache = m_Cache6
		this.moveStopHits = moveStopHits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void WriteToDisplayClass(ProjectM.MoveEntitySystem/<>c__DisplayClass7_0& displayClass)
		ProjectM.CurveCollection curveCollection = this.curveCollection
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.isServer = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.curveCollection = curveCollection
		displayClass.entityManager = entityManager
		System.Double serverTime = this.serverTime
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.serverTime = serverTime
		System.Single deltaTime = this.deltaTime
		displayClass.teamChecker = teamChecker
		displayClass.deltaTime = deltaTime
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.collisionWorld = collisionWorld
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		displayClass. = collisionWorld
		  = this.
		this. = collisionWorld
		  = deltaTime.
		this.isServer = constant2
		  = deltaTime.
		this.serverTime = collisionWorld
		  = deltaTime.
		this. = constant2
		  = deltaTime.
		this.teamChecker._EntityManager = collisionWorld
		  = deltaTime.
		this.teamChecker._TeamsChecked.m_DeprecatedAllocator = constant2
		  = deltaTime.
		this.collisionWorld = collisionWorld
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		this.collisionWorld.Broadphase = constant2
		Unity.Entities.LookupCache m_Cache = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead = this.getDead
		displayClass.getTranslation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getDead.m_Cache
		displayClass.getDead = getDead
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger = this.getMoveStopTrigger
		displayClass.getDead.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getMoveStopTrigger.m_Cache
		displayClass.getMoveStopTrigger = getMoveStopTrigger
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = this.getEntityCategory
		displayClass.getMoveStopTrigger.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getEntityCategory.m_Cache
		displayClass.getEntityCategory = getEntityCategory
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision = this.getDynamicCollision
		displayClass.getEntityCategory.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = this.getDynamicCollision.m_Cache
		displayClass.getDynamicCollision = getDynamicCollision
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial = this.getImmaterial
		displayClass.getDynamicCollision.m_Cache = m_Cache5
		Unity.Entities.LookupCache m_Cache6 = this.getImmaterial.m_Cache
		displayClass.getImmaterial = getImmaterial
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> moveStopHits = this.moveStopHits
		displayClass.getImmaterial.m_Cache = m_Cache6
		displayClass.moveStopHits = moveStopHits
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Velocity> runtime_velocity = runtimes.runtime_velocity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Movement> runtime_movement = runtimes.runtime_movement
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityInput> runtime_input = runtimes.runtime_input
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    ProjectM.MoveVelocity moveVelocity = .For(local5) //(Int32 i)

		    ProjectM.Movement movement = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	System.Void ScheduleTimeInitialize(ProjectM.MoveEntitySystem componentSystem, ProjectM.MoveEntitySystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MoveEntitySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant17
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.MapCollision>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_MapCollision_1 = constant21
		this._ComponentDataFromEntity_MapCollision_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.DynamicCollision>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_DynamicCollision_2 = constant25
		this._ComponentDataFromEntity_DynamicCollision_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Mounter_3 = constant29
		this._ComponentDataFromEntity_Mounter_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_TargetDirection_4 = constant33
		this._ComponentDataFromEntity_TargetDirection_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Dead_5 = constant35
		this._ComponentDataFromEntity_Dead_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement/ProjectM.RunWithoutJobSystem_00000EB0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement <>c__DisplayClass_DoMovement = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement>()
		return


