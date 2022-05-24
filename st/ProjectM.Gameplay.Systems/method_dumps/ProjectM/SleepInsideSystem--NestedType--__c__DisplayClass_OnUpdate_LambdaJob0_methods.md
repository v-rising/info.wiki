Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnSleepingBuff& sleepingBuff, ProjectM.Buff& buff, ProjectM.SpellTarget& spellTarget, ProjectM.InsideBuff& insideBuff)
		ulong local6 = 0
		System.Int64 local7 = 224
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int64 local11 = 376

		T local12 = .Item
		  = .

		T local13 = .Item
		sleepingBuff. = local9
		sleepingBuff.Rotation = constant24
		ulong local14 = 0

		Unity.Entities.EntityManager local15 = .EntityManager

		ProjectM.EntityInput local16 = .GetComponentData<ProjectM.EntityInput>(local14) //(Entity entity)
		ulong local17 = 0
		System.Int64 local18 = 0x800000000000
		System.Single local19 = local16.AimPosition.z
		Unity.Mathematics.float3 local20 = local16.AimDirection
		Unity.Mathematics.float3 local21 = local16.AimPositionPlane
		System.Int32 local22 = local16.HoveredEntity.Version
		ProjectM.InputState local23 = local16.State
		ProjectM.InputFlag local24 = local16.State.InputsDown
		ProjectM.InputFlag local25 = local16.State.InputsUpInThisContext
		System.Single local26 = local16.AimPosition.z
		Unity.Mathematics.float3 local27 = local16.AimDirection
		Unity.Mathematics.float3 local28 = local16.AimPositionPlane
		System.Int32 local29 = local16.HoveredEntity.Version
		ProjectM.InputState local30 = local16.State

		System.Boolean local31 = .IsInputPressed()

		if (local31 != False)

		    System.Boolean local32 = .TryGetValue()

		    if (local32 != False)
		        ulong local33 = 0

		        Unity.Entities.EntityManager local34 = .EntityManager
		        ulong local35 = 0

		        System.Boolean local36 = ProjectM.BuffUtility.HasBuff()

		        if (local36 == False)
		            EntityCommandBufferSafe local37 = this.spawnCommandBuffer
		            ulong local38 = 0
		            EntityCommandBufferSafe local39 = this.destroyCommandBuffer
		            ulong local40 = 0

		            ProjectM.BuffUtility/GetBuffComponentsFuncs local41 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		            System.Int64 local42 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SleepInsideSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.prefabMap = prefabMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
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
		  = displayClass.
		this.<>4__this = constant2
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = constant2
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = constant2
		  = displayClass.
		this. = collisionWorld
		this. = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SleepInsideSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.prefabMap = prefabMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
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
		displayClass. = collisionWorld
		  = this.
		displayClass.<>4__this = constant2
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = constant2
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = constant2
		  = this.
		displayClass. = collisionWorld
		displayClass. = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnSleepingBuff spawnSleepingBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.InsideBuff insideBuff = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SleepInsideSystem componentSystem, ProjectM.SleepInsideSystem/<>c__DisplayClass4_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(SleepInsideSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant14
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant18
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TravelBuff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_TravelBuff_2 = constant20
		this._ComponentDataFromEntity_TravelBuff_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SleepInsideSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


