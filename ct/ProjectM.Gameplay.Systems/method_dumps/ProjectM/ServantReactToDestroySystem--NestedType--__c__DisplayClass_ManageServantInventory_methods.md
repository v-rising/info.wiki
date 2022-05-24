Type: <>c__DisplayClass_ManageServantInventory


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantEquipment& servantEquipment, ProjectM.ServantConnectedCoffin& connectedCoffin)
		System.Int32 120 = 120
		ulong local6 = 0
		ulong local7 = 0
		  = connectedCoffin.

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		if (boolean != False)

		    if ( == local7)
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)

		        servantEquipment.GetAllEquipmentEntities(local6) //(NativeList`1 equipment)

		        System.Int32 length = .Length

		        if (local7 < length)
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            Unity.Entities.Entity item = .Item
		            ulong local15 = 0

		            ProjectM.Shared.DestroyUtility.DestroyWithReason(commandBuffer, item, local15, 20) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyReason reason, DestroyDebugReason debugReason)
		            local7 += 1
		        endif
                
		        local7 += 1

		        .Dispose()

		        if (local6 != 0)
                    goto INSN_181B00DF4
                endif

		        if (local7 == 0)
                    goto INSN_181B00D4D
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 154)
                    goto INSN_181B00DD5
                endif
		    endif
            
		    ProjectM.NetworkedEntity weaponSlotEntity = servantEquipment.WeaponSlotEntity
		    ProjectM.NetworkedEntity grimoireSlotEntity = servantEquipment.GrimoireSlotEntity
		    ProjectM.NetworkedEntity armorFootgearSlotEntity = servantEquipment.ArmorFootgearSlotEntity
		    ProjectM.NetworkedEntity armorLegsSlotEntity = servantEquipment.ArmorLegsSlotEntity
		    ProjectM.NetworkedEntity armorGlovesSlotEntity = servantEquipment.ArmorGlovesSlotEntity

		    .AddComponent<ProjectM.ServantEquipment>()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.InventoryUtilitiesServer.CopyInventory()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181B00DF4:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	System.Void ReadFromDisplayClass(ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	System.Void WriteToDisplayClass(ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local5 = 0

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory <>c__DisplayClass_ManageServantInventory = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ManageServantInventory.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_servantEquipment._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
	System.Void ScheduleTimeInitialize(ProjectM.ServantReactToDestroySystem componentSystem, ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return


