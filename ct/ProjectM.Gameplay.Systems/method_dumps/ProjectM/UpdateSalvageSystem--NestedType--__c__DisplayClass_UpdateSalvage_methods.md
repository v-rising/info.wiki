Type: <>c__DisplayClass_UpdateSalvage


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Salvagestation& station, ProjectM.CastleWorkstation& castleWorkstation)
		ulong local5 = 0
		System.Int32 96 = 96

		Unity.Entities.EntityManager entityManager = .EntityManager
		  = station.
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local10) //(Entity entity)
		  = componentData.

		.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity _Entity = station.OutputInventoryEntity._Entity
		ulong local16 = 0

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local16) //(Entity entity)
		  = componentData2.

		.SetComponentData<Unity.Transforms.Translation>()

		if (station.Active != local5)
		    station.Status = local5
		      = station.

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean != False)
		        Unity.Entities.Entity _Entity2 = station.OutputInventoryEntity._Entity

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>()

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        ProjectM.StationServants componentData3 = .GetComponentData<ProjectM.StationServants>(entity) //(Entity entity)

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        ProjectM.EditableTileModel componentData4 = .GetComponentData<ProjectM.EditableTileModel>()

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		        Unity.Entities.EntityManager entityManager9 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer2 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>()

		        Unity.Entities.EntityManager entityManager10 = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager11 = .EntityManager

		            ProjectM.CastleBuilding.CastleHeartConnection componentData5 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		              = componentData5.

		            Unity.Entities.EntityManager entityManager12 = .EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		            if (boolean3 != False)

		                System.Boolean isProcessing = entityManager12.IsProcessing
		            endif
                    
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Single resourceRequirementsMultiplier = entity.GetResourceRequirementsMultiplier()
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Single progressSpeedMultiplier = entity.GetProgressSpeedMultiplier()

		            entity..ctor(2) //(Allocator allocator)

		            ProjectM.InventoryBuffer firstItem = entity.GetFirstItem()
		            ulong local57 = 0
		            station.CurrentItemGuid = firstItem

		            [instruction error - managed method being called is null]
		            ProjectM.NetworkedEntity local59 = firstItem.ItemEntity
		            System.Int32 local60 = entity.Index

		            [instruction error - managed method being called is null]
		            ulong local61 = 0
		            station.IsWorking = firstItem

		            [instruction error - managed method being called is null]
		            ulong local62 = 0
		            ProjectM.NetworkedEntity local63 = firstItem.ItemEntity
		            System.Int32 local64 = entity.Index

		            [instruction error - managed method being called is null]

		            if (firstItem != 0)
                        goto INSN_181A25BE4
                    endif
		            station.Progress = local5

		            Unity.Entities.EntityManager entityManager13 = .EntityManager

		            System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory(entityManager13, _Entity, local62) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		            if (boolean4 == False)
                        goto INSN_181A25BB5
                    endif
		            ulong local70 = 0

		            [instruction error - managed method being called is null]
		            System.Int32 local72 = entity.Index

		            [instruction error - managed method being called is null]
		            local5 += 1
		            System.Int32 24 = 24

		            INSN_181A25BB5:
		            . = 2

		            INSN_181A25BE4:

		            Unity.Entities.EntityManager entityManager14 = .EntityManager

		            System.Boolean boolean5 = ProjectM.InventoryUtilities.HasItemInInventory2()

		            if (boolean5 == False)
                        goto INSN_181A25E84
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		              = entityManager14.

		            System.Boolean boolean6 = entityManager14.HasBloodEssence()

		            if (boolean6 == False)
                        goto INSN_181A25CA2
                    endif
		            ulong local78 = 0

		            Unity.Core.TimeData time = .Time
		            System.Single local80 = progressSpeedMultiplier * time.DeltaTime

		            INSN_181A25CA2:

		            Unity.Entities.Entity item = .Item

		            System.Boolean boolean7 = .TryGetSyncedEntity(local78) //(Entity& entity)

		            Unity.Entities.EntityManager entityManager15 = .EntityManager

		            ProjectM.Shared.Salvageable componentData6 = .GetComponentData<ProjectM.Shared.Salvageable>()

		            Unity.Entities.EntityManager entityManager16 = .EntityManager

		            System.Boolean boolean8 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		            if (boolean8 == False)
                        goto INSN_181A25E20
                    endif

		            System.Int32 length = entityManager16.Length

		            if (length <= 0)
                        goto INSN_181A25E20
                    endif

		            ProjectM.RecipeOutputBuffer item2 = entityManager16.Item
		            ulong local93 = 0

		            Unity.Entities.EntityManager entityManager17 = .EntityManager
		            //UNKNOWN CLASS OFFSET READ HERE
		              = local93.
		            ProjectM.PrefabGUID local95 = item2.Guid

		            System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		            local5 += 1

		            System.Int32 length2 = entityManager17.Length

		            INSN_181A25E20:

		            entityManager17.Dispose()
		        endif
                
		        return

		        INSN_181A25E84:
		        ulong local98 = 0

		        [instruction error - managed method being called is null]
		        station.CurrentItemGuid = componentData2
		        station.Progress = local5
		        station.IsWorking = local5
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	System.Void ReadFromDisplayClass(ProjectM.UpdateSalvageSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = displayClass.prefabMapping
		this.prefabMapping = prefabMapping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	System.Void WriteToDisplayClass(ProjectM.UpdateSalvageSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = this.prefabMapping
		displayClass.prefabMapping = prefabMapping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage <>c__DisplayClass_UpdateSalvage = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_UpdateSalvage.OriginalLambdaBody()

		.WriteBack()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_station._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage
	System.Void ScheduleTimeInitialize(ProjectM.UpdateSalvageSystem componentSystem, ProjectM.UpdateSalvageSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping = displayClass.prefabMapping
		this.prefabMapping = prefabMapping
		return


