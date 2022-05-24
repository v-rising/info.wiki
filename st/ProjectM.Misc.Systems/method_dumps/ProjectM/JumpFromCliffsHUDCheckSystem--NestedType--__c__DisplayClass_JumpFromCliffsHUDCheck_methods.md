Type: <>c__DisplayClass_JumpFromCliffsHUDCheck


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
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

		    if (constant17 == 0)
                goto INSN_180AB03B5
            endif
		endif
        

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_180AB02AD
        endif

		T item2 = .Item
		  = .

		if (item2 == 0)
            goto INSN_180AB03B5
        endif

		INSN_180AB02AD:

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_180AB02E8
        endif

		ProjectM.IsSpellControlled item3 = .Item

		if (item3 != 0)
            goto INSN_180AB03B5
        endif

		INSN_180AB02E8:
		  = translation.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		System.Boolean boolean4 = ProjectM.Tiles.TileMapCollisionMath.CheckStaticCircle()

		if (boolean4 == False)
            goto INSN_180AB03A0
        endif
		this.shouldBeAbleToJumpDown = True

		INSN_180AB03A0:
		  = translation.
		this.playerPos.z = boolean4

		INSN_180AB03B5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void ReadFromDisplayClass(ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/MapData local2 = displayClass.mapData
		System.Boolean local3 = displayClass.shouldBeAbleToJumpDown
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local4 = displayClass.mapData._GetTileCollision
		this.shouldBeAbleToJumpDown = local3
		System.Single local5 = displayClass.playerPos.z
		this.mapData = local2
		  = displayClass.
		this. = local4



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void WriteToDisplayClass(ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean local2 = this.shouldBeAbleToJumpDown
		  = this.
		displayClass.shouldBeAbleToJumpDown = local2
		System.Single local3 = this.playerPos.z
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData._GetTileCollision = 
		  = this.
		displayClass. = constant1
		  = this.



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		if (constant1 == local4)
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	System.Void ScheduleTimeInitialize(ProjectM.JumpFromCliffsHUDCheckSystem componentSystem, ProjectM.JumpFromCliffsHUDCheckSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant21
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Movement_1 = constant25
		this._ComponentDataFromEntity_Movement_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_2 = constant29
		this._ComponentDataFromEntity_IsSpellControlled_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck/ProjectM.RunWithoutJobSystem_0000009D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck <>c__DisplayClass_JumpFromCliffsHUDCheck = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.JumpFromCliffsHUDCheckSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsHUDCheck>()
		return


