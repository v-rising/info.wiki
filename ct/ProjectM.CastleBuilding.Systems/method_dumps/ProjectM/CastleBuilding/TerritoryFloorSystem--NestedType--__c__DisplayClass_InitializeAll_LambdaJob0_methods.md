Type: <>c__DisplayClass_InitializeAll_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleBuilding.TerritoryTile& territoryTile, ProjectM.CastleBuilding.CastleFloor& castleFloor, ProjectM.EditableTileModel& editableTileModel, ProjectM.TilePosition& tilePosition)
		ulong local7 = 0

		Unity.Entities.Entity neighbourFloor = castleFloor.GetNeighbourFloor(local7) //(CardinalDirection direction)
		ulong local9 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local12 = 1
		System.UInt32 local14 = local12 + 1

		Unity.Entities.Entity neighbourFloor2 = castleFloor.GetNeighbourFloor()
		ulong local16 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		Unity.Entities.Entity neighbourFloor3 = castleFloor.GetNeighbourFloor()
		ulong local21 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local24 = 1

		Unity.Entities.Entity neighbourFloor4 = castleFloor.GetNeighbourFloor()
		ulong local27 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local30 = 1

		if ( != 0)
		      = local30.

		    if (neighbourFloor4 != 0)

		        if (neighbourFloor4 != 0)

		            if (neighbourFloor4 != 0)

		                if (neighbourFloor4 == 1)
		                else
		                else
		                endif
                        

		                .set_Item()
		                Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity

		                System.Boolean isAllies = this.IsAllies(entity, localPlayerEntity) //(Entity selfEntity, Entity targetEntity)

		                if (isAllies == False)
                            goto INSN_182303B56
                        endif

		                INSN_182303B56:

		                .set_Item()
		                  = entity.

		                .set_Item()
		                neighbourFloor4 += local24

		                .Add()
		                neighbourFloor4 += local30

		                if (isAllies == False)
                            goto INSN_182303D77
                        endif

		                if (neighbourFloor4 == 1)
                            goto INSN_182303CF5
                        endif

		                if (neighbourFloor4 == 2)
                            goto INSN_182303C52
                        endif

		                if (neighbourFloor4 == 3)
                            goto INSN_182303BF9
                        endif

		                if (neighbourFloor4 != 4)
                            goto INSN_182303DB8
                        endif

		                INSN_182303BF9:

		                if (local30 == 0)
                            goto INSN_182303C46
                        endif

		                if (local12 == 0)
                            goto INSN_182303C3A
                        endif

		                if (local12 == 0)
                            goto INSN_182303C2E
                        endif

		                INSN_182303C2E:

		                INSN_182303C3A:

		                INSN_182303C46:

		                INSN_182303C52:
		                System.Int64 local37 = 1

		                if (local30 != local37)
                            goto INSN_182303C77
                        endif

		                if (local24 != local37)
                            goto INSN_182303C77
                        endif

		                INSN_182303C77:

		                if (local12 != local37)
                            goto INSN_182303C94
                        endif

		                if (local12 != local37)
                            goto INSN_182303CB1
                        endif

		                INSN_182303C94:

		                if (local12 != local37)
                            goto INSN_182303CB1
                        endif

		                if (local24 != local37)
                            goto INSN_182303CCB
                        endif

		                INSN_182303CB1:

		                if (local24 != local37)
                            goto INSN_182303CCB
                        endif

		                if (local12 != local37)
                            goto INSN_182303CE5
                        endif

		                INSN_182303CCB:

		                if (local12 != local37)
                            goto INSN_182303CE5
                        endif

		                if (local30 != local37)
                            goto INSN_182303CE5
                        endif

		                INSN_182303CE5:

		                INSN_182303CF5:
		                System.Int64 local38 = 1

		                if (local24 == local38)
                            goto INSN_182303D35
                        endif

		                if (local12 == local38)
                            goto INSN_182303D2C
                        endif

		                if (local30 == local38)
                            goto INSN_182303D27
                        endif

		                INSN_182303D27:

		                INSN_182303D2C:

		                INSN_182303D35:

		                .Add()

		                if (local38 == 1)
                            goto INSN_182303D5A
                        endif

		                if (local38 != 0)
                            goto INSN_182303DB8
                        endif

		                INSN_182303D5A:
		                  = entity.

		                System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		                if (boolean != False)
                            goto INSN_182303DB8
                        endif

		                INSN_182303D77:

		                .Add()
		                  = entity.

		                System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		                if (boolean2 == False)
                            goto INSN_182303DB8
                        endif

		                INSN_182303DB8:

		                .Add()
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass14_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile> entitiesToSetMeshFor = displayClass.entitiesToSetMeshFor
		Unity.Entities.Entity localPlayerEntity = displayClass.localPlayerEntity
		this.localPlayerEntity = localPlayerEntity
		this.entitiesToSetMeshFor = entitiesToSetMeshFor
		Unity.Collections.NativeList`1<System.Int32> meshToSet = displayClass.meshToSet
		this.meshToSet = meshToSet
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSet = displayClass.disableRenderingActionToSet
		this.disableRenderingActionToSet = disableRenderingActionToSet
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass14_0& displayClass)
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile> entitiesToSetMeshFor = this.entitiesToSetMeshFor
		Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity
		displayClass.localPlayerEntity = localPlayerEntity
		displayClass.entitiesToSetMeshFor = entitiesToSetMeshFor
		Unity.Collections.NativeList`1<System.Int32> meshToSet = this.meshToSet
		displayClass.meshToSet = meshToSet
		Unity.Collections.NativeList`1<System.Int32> disableRenderingActionToSet = this.disableRenderingActionToSet
		displayClass.disableRenderingActionToSet = disableRenderingActionToSet
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CastleBuilding.CastleFloor> runtime_castleFloor = runtimes.runtime_castleFloor
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.TerritoryTile territoryTile = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleFloor castleFloor = .For(local5) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local5) //(Int32 i)

		    ProjectM.TilePosition tilePosition = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.TerritoryFloorSystem componentSystem, ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TerritoryFloorSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.ShaderProperty_DrawLine> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Presentation.ShaderProperty_DrawLine>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ShaderProperty_DrawLine_0 = constant12
		this._ComponentDataFromEntity_ShaderProperty_DrawLine_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.ShaderProperty_IsAlly> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Presentation.ShaderProperty_IsAlly>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ShaderProperty_IsAlly_1 = constant16
		this._ComponentDataFromEntity_ShaderProperty_IsAlly_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Rendering.DisableRendering> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Rendering.DisableRendering>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_DisableRendering_2 = constant18
		this._ComponentDataFromEntity_DisableRendering_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_00000175$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0 <>c__DisplayClass_InitializeAll_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_InitializeAll_LambdaJob0>()
		return


