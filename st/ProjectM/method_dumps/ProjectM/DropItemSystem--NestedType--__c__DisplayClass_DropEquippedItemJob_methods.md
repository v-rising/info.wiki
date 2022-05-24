Type: <>c__DisplayClass_DropEquippedItemJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.DropEquippedItemEvent& dropItem, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean isValidEquipmentType = ProjectM.Equipment.IsValidEquipmentType()

		if (isValidEquipmentType != False)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()
		    ProjectM.NetworkedEntity armorLegsSlotEntity = componentData.ArmorLegsSlotEntity

		    ProjectM.PrefabGUID equipmentItemId = .GetEquipmentItemId()
		    System.Int32 local32 = equipmentItemId.GuidHash

		    ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		    System.Int32 version = equipmentEntity._Entity.Version

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ItemData>()

		    if (boolean != False)

		        System.Boolean soulBound = entityManager2.SoulBound

		        if (soulBound == False)
		            ulong local40 = 0

		            if ( > local40)
		                ulong local41 = 0
		                Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters

		                [instruction error - managed method being called is null]

		                if (dropImpairedCharacters != 0)
                            goto INSN_1847531B9
                        endif
		                local40 += 1
		                local41 += 24
		            endif
                    

		            System.Boolean isEquipped = entityManager2.IsEquipped()

		            if (isEquipped == False)
                        goto INSN_1847531B9
                    endif

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            ProjectM.Equippable componentData2 = .GetComponentData<ProjectM.Equippable>()
		            ulong local50 = 0
		            System.Int32 version2 = componentData2.EquipBuff.Version

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		              = componentData2.

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            .SetComponentData<ProjectM.Equippable>()

		            .UnequipItem()

		            Unity.Entities.EntityManager entityManager5 = .EntityManager
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.
		              = entityManager5.

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		              = componentData3.

		            Unity.Entities.EntityManager entityManager7 = .EntityManager

		            Unity.Entities.Entity entity = .CreateEntity()

		            Unity.Entities.EntityManager entityManager8 = .EntityManager

		            System.Boolean boolean2 = .AddComponentData<ProjectM.DropItemAroundPosition>()

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Shared>()

		            if (boolean3 == False)
                        goto INSN_1847531B9
                    endif

		            Unity.Entities.EntityManager entityManager10 = .EntityManager
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.
		              = entityManager10.

		            .SetComponentData<ProjectM.AbilityBar_Shared>()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	System.Void ReadFromDisplayClass(ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	System.Void WriteToDisplayClass(ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters
		displayClass.dropImpairedCharacters = dropImpairedCharacters
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.DropEquippedItemEvent dropEquippedItemEvent = .For()

		T t = .For()

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob <>c__DisplayClass_DropEquippedItemJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_DropEquippedItemJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_dropItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropEquippedItemJob
	System.Void ScheduleTimeInitialize(ProjectM.DropItemSystem componentSystem, ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		return


