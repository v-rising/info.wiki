Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.CastleBuilding.CastleBuildingAttachmentRemovedEvent& removedEvent)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity childEntity = removedEvent.ChildEntity

		System.Boolean boolean = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(childEntity) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer> buffer = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(local8) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            [instruction error - managed method being called is null]

		            if (item != 0)
		                ulong local17 = 0

		                Unity.Entities.EntityManager entityManager3 = .EntityManager

		                System.Boolean boolean2 = .Exists(local17) //(Entity entity)

		                if (boolean2 != False)
		                    ulong local21 = 0

		                    Unity.Entities.EntityManager entityManager4 = .EntityManager
		                    ulong local24 = 0

		                    ProjectM.Shared.DestroyUtility.Destroy(entityManager4, local21, local24) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		                endif
                        
		                ulong local25 = 0

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer> buffer2 = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(local25) //(Entity entity)

		                .RemoveAt(local3) //(Int32 index)
		            endif
                    
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>()

		        if (boolean3 == False)
                    goto INSN_18496C1BC
                endif
		        ulong local33 = 0

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer> buffer3 = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(local33) //(Entity entity)

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_18496C1BC
                endif

		        T item2 = .Item

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_18496C1A2
                endif

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_18496C1A2
                endif
		        ulong local41 = 0

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        System.Boolean boolean4 = .Exists(local41) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_18496C15D
                endif
		        ulong local45 = 0

		        Unity.Entities.EntityManager entityManager9 = .EntityManager
		        ulong local48 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager9, local45, local48) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		        INSN_18496C15D:
		        ulong local49 = 0

		        Unity.Entities.EntityManager entityManager10 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer> buffer4 = .GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachmentActiveBuffsBuffer>(local49) //(Entity entity)

		        .RemoveAt(local3) //(Int32 index)

		        INSN_18496C1A2:
		        local3 += 1

		        System.Int32 length4 = .Length

		        INSN_18496C1BC:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()

		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		System.Int32 80 = 80

		.PrepareToExecuteWithStructuralChanges()

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<T> structuralChangeRuntime = .PrepareToExecuteWithStructuralChanges()
		this._runtimes = local10
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem componentSystem, ProjectM.CastleBuilding.CastleBuildingAttachmentBuffSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1


