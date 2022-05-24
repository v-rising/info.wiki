Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CastleBuilding.CastleBuildingAttachmentAddedEvent& addedEvent)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3

		..ctor(local4, 3) //(Int32 capacity, Allocator allocator)
		ulong local5 = 0

		Unity.Entities.EntityManager local6 = .EntityManager
		Unity.Entities.Entity local7 = addedEvent.ChildEntity

		System.Boolean local8 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(local7) //(Entity entity)

		if (local8 != False)
		    ulong local9 = 0

		    Unity.Entities.EntityManager local10 = .EntityManager
		    Unity.Entities.Entity local11 = addedEvent.ChildEntity

		    Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff> local12 = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(local9) //(Entity entity)

		    System.Int32 local14 = .Length

		    if (local14 > 0)

		        T local15 = .Item
		        ulong local16 = 0
		        ProjectM.Tiles.PlacementTypeData local17 = addedEvent.PlacementTypes
		          = .
		        ProjectM.Tiles.PlacementTypeFloorFlags local18 = addedEvent.PlacementTypes.FloorFlags
		        ProjectM.Tiles.PlacementTypeData local19 = addedEvent.AttachTo
		        ProjectM.Tiles.PlacementTypeFloorFlags local20 = addedEvent.AttachTo.FloorFlags

		        System.Boolean local21 = ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem.ShouldApplyBuff()

		        if (local21 != False)
		            Unity.Entities.Entity local22 = addedEvent.ChildEntity

		            if (local21 == False)
		            else

		                if (local21 == True)
		                endif
                        
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local23 = this.prefabLookupMap
		                System.Int64 local24 = 2
		                System.Int32 128 = 128

		                if (local21 == True)
		                    EntityCommandBufferSafe local25 = this.spawnCommandBuffer
		                    EntityCommandBufferSafe local26 = this.destroyCommandBuffer

		                    ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem.CreateBuff()
		                endif
                        
		                local3 += 1

		                System.Int32 local31 = .Length
		            endif
                    
		            ulong local32 = 0

		            Unity.Entities.EntityManager local33 = .EntityManager

		            System.Boolean local34 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>()

		            if (local34 == False)
                        goto INSN_182305BBD
                    endif
		            ulong local35 = 0

		            Unity.Entities.EntityManager local36 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff> local37 = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentApplyBuff>(local35) //(Entity entity)

		            System.Int32 local38 = .Length

		            if (local38 <= 0)
                        goto INSN_182305BBD
                    endif

		            T local39 = .Item
		            ulong local40 = 0
		            ProjectM.Tiles.PlacementTypeData local41 = addedEvent.PlacementTypes
		              = .
		            ProjectM.Tiles.PlacementTypeFloorFlags local42 = addedEvent.PlacementTypes.FloorFlags
		            ProjectM.Tiles.PlacementTypeData local43 = addedEvent.AttachTo
		            ProjectM.Tiles.PlacementTypeFloorFlags local44 = addedEvent.AttachTo.FloorFlags

		            System.Boolean local45 = ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem.ShouldApplyBuff()

		            if (local45 == False)
                        goto INSN_182305BA3
                    endif

		            if (local45 != False)
                        goto INSN_182305A63
                    endif
		            Unity.Entities.Entity local46 = addedEvent.ChildEntity

		            INSN_182305A63:

		            if (constant59 != 1)
                        goto INSN_182305BA3
                    endif
		            Unity.Entities.Entity local47 = addedEvent.ChildEntity
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local48 = this.prefabLookupMap
		            System.Int64 local49 = 2

		            if (constant59 != 1)
                        goto INSN_182305AB0
                    endif
		            EntityCommandBufferSafe local50 = this.spawnCommandBuffer
		            EntityCommandBufferSafe local51 = this.destroyCommandBuffer

		            ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem.CreateBuff()

		            INSN_182305BA3:
		            local3 += 1

		            System.Int32 local55 = .Length

		            INSN_182305BBD:
		            System.Int64 local56 = 3

		            NativeHashMapExtensions.GetUniqueKeyArray<Unity.Entities.Entity, ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>()

		            Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> local58 = .GetValuesForKey(local2) //(TKey key)
		              = local58.



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		System.Int64 local3 = 2
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = local3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		System.Int64 local3 = 2
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = local3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CastleBuilding.CastleBuildingAttachmentAddedEvent castleBuildingAttachmentAddedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(castleBuildingAttachmentAddedEvent) //(CastleBuildingAttachmentAddedEvent& addedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem componentSystem, ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


