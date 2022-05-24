Type: <>c__DisplayClass_SetupTravels


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TravelToTarget& travelToTarget, ProjectM.SpellTarget& interactTarget, ProjectM.Buff& buff)

		[instruction error - managed method being called is null]
		travelToTarget.Target._Entity.Version = float4x4

		if (travelToTarget.OffsetType == 3)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                T item = .Item
		                  = .

		                T item2 = .Item

		                T item3 = .Item
		                  = .

		                T item4 = .Item

		                ProjectM.CollisionRadius item5 = .Item

		                ProjectM.TravelToTargetRadius item6 = .Item

		                if ( <= )
		                else
		                endif
                        
		                ulong local19 = 0
		                ulong local20 = 0

		                Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.RotateY()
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

		                ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircle()

		                if (collisionData == 0)
                            goto INSN_181C50787
                        endif

		                if (1 != 0xFFFFFFFFFFFFFFFF)
                            goto INSN_181C5074C
                        endif

		                INSN_181C5074C:

		                INSN_181C50787:
		                travelToTarget.EndPositionTarget.z = collisionData
		            endif
                    
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void ReadFromDisplayClass(ProjectM.TravelToTargetSpawnSystem/<>c__DisplayClass3_0& displayClass)
		ProjectM.Tiles.TileMapCollisionMath/MapData local2 = displayClass.mapData
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local3 = displayClass.mapData._GetTileCollision
		this.mapData = local2
		  = displayClass.
		this. = local3



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void WriteToDisplayClass(ProjectM.TravelToTargetSpawnSystem/<>c__DisplayClass3_0& displayClass)
		  = this.
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData._GetTileCollision = 
		  = this.
		displayClass. = constant1
		  = this.



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpellTarget> runtime_interactTarget = runtimes.runtime_interactTarget
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TravelToTarget travelToTarget = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	System.Void ScheduleTimeInitialize(ProjectM.TravelToTargetSpawnSystem componentSystem, ProjectM.TravelToTargetSpawnSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TravelToTargetSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelToTargetRadius> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TravelToTargetRadius>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_TravelToTargetRadius_0 = constant16
		this._ComponentDataFromEntity_TravelToTargetRadius_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant20
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.CollisionRadius>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_CollisionRadius_2 = constant24
		this._ComponentDataFromEntity_CollisionRadius_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant28
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Rotation_4 = constant30
		this._ComponentDataFromEntity_Rotation_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels/ProjectM.RunWithoutJobSystem_0000058C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels <>c__DisplayClass_SetupTravels = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels>()
		return


