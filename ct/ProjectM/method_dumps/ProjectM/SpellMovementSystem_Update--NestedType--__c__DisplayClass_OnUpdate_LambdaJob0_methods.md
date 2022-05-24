Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.SpellMovement& spellMovement, ProjectM.LifeTime& lifeTime, ProjectM.Age& age)
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID item = .Item
		endif
        
		System.Boolean isServer = this.isServer

		ProjectM.SpellMovementShared.SpellUpdate()

		ProjectM.DebugHelper.LogIfNaN()

		if (constant14 > 0x7F800000)
            goto INSN_181C1E16D
        endif

		if (isServer != False)
            goto INSN_181C1E16D
        endif

		if (3 > 0x7F800000)
            goto INSN_181C1E16D
        endif
		  = translation.
		translation. = isServer

		if (3 == 0x7F800000)
            goto INSN_181C1E0C2
        endif

		if ( == 0)
            goto INSN_181C1E0C2
        endif

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		rotation.Value = constant32

		INSN_181C1E0C2:

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181C1E110
        endif

		T item2 = .Item

		.set_Item(entity, entity) //(Entity entity, T value)

		INSN_181C1E110:

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181C1E16D
        endif

		T item3 = .Item

		.set_Item(entity, entity) //(Entity entity, T value)

		INSN_181C1E16D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SpellMovementSystem_Update/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		System.Boolean isServer = displayClass.isServer
		this.isServer = isServer
		this.curveCollection = curveCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SpellMovementSystem_Update/<>c__DisplayClass2_0& displayClass)
		System.Boolean isServer = this.isServer
		displayClass.isServer = isServer
		displayClass.curveCollection = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LifeTime> runtime_lifeTime = runtimes.runtime_lifeTime
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.SpellMovement spellMovement = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SpellMovementSystem_Update componentSystem, ProjectM.SpellMovementSystem_Update/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpellMovementSystem_Update componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant13
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_LastTranslation_1 = constant16
		this._ComponentDataFromEntity_LastTranslation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Velocity_2 = constant18
		this._ComponentDataFromEntity_Velocity_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000010DE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpellMovementSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


