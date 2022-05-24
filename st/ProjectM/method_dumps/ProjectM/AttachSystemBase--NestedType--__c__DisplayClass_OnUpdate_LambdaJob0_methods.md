Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Attach& attach)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<Unity.Entities.DestroyTag>()

		if (boolean == False)
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean2 = .Exists()

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean3 = .HasComponent<Unity.Entities.SceneTag>()

		            if (boolean3 == False)

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.AttachParentId>()

		                if (boolean4 == False)

		                    Unity.Entities.EntityManager entityManager5 = .EntityManager

		                    System.Boolean boolean5 = .HasComponent<ProjectM.AttachedBuffer>()

		                    if (boolean5 != False)

		                        System.String nameAndPrefabGuid = .GetNameAndPrefabGuid(entity) //(Entity entity)

		                        System.String nameAndPrefabGuid2 = .GetNameAndPrefabGuid()

		                        System.String string = System.String.Concat(nameAndPrefabGuid, " is trying to attach to parent: ", nameAndPrefabGuid2, ". Parent doesn't have an AttachParentId but it has an AttachedBuffer which is an error.") //(String str0, String str1, String str2, String str3)

		                        UnityEngine.Debug.LogError(string) //(Object message)
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager6 = .EntityManager

		                    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AttachedBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		                    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'AttachParentId' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		                    ulong local39 = 0

		                    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		                    .AddComponents()

		                    Unity.Entities.EntityManager entityManager7 = .EntityManager
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    System.Int32 freeParentIndex = .GetFreeParentIndex()

		                    .SetComponentData<ProjectM.AttachParentId>()
		                endif
                        

		                Unity.Entities.EntityManager entityManager8 = .EntityManager

		                System.Boolean boolean6 = .HasComponent<Unity.Transforms.Translation>(entity) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_18471783F
                        endif

		                Unity.Entities.EntityManager entityManager9 = .EntityManager

		                System.Boolean boolean7 = .HasComponent<Unity.Transforms.Translation>()

		                if (boolean7 == False)
                            goto INSN_18471783F
                        endif

		                Unity.Entities.EntityManager entityManager10 = .EntityManager
		                ulong local54 = 0

		                Unity.Entities.EntityManager entityManager11 = .EntityManager

		                Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local54) //(Entity entity)
		                  = componentData.

		                .SetComponentData<Unity.Transforms.Translation>()

		                INSN_18471783F:

		                Unity.Entities.EntityManager entityManager12 = .EntityManager

		                ProjectM.AttachParentId componentData2 = .GetComponentData<ProjectM.AttachParentId>()
		                System.Int32 local60 = componentData2.Index

		                Unity.Entities.EntityManager entityManager13 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()

		                Unity.Entities.EntityManager entityManager14 = .EntityManager

		                System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                System.Int32 int32 = entityManager14.Add(entity) //(T elem)

		                Unity.Entities.EntityManager entityManager15 = .EntityManager

		                System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Attached' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		                System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'AttachedDepth' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		                ulong local78 = 0

		                ..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		                .AddComponents()

		                Unity.Entities.EntityManager entityManager16 = .EntityManager

		                .SetComponentData<ProjectM.Attached>()

		                Unity.Entities.EntityManager entityManager17 = .EntityManager

		                System.Boolean boolean9 = .HasComponent<ProjectM.AttachedDepth>()

		                if (boolean9 == False)
                            goto INSN_184717A8E
                        endif

		                Unity.Entities.EntityManager entityManager18 = .EntityManager

		                ProjectM.AttachedDepth sharedComponentData = .GetSharedComponentData<ProjectM.AttachedDepth>()

		                INSN_184717A8E:

		                Unity.Entities.EntityManager entityManager19 = .EntityManager

		                ProjectM.AttachSystemBase.UpdateDepthRecursively(entityManager19, entity, local3) //(EntityManager entityManager, Entity entity, Int32 depth)

		                Unity.Entities.EntityManager entityManager20 = .EntityManager

		                System.Boolean boolean10 = .HasComponent<Unity.Transforms.Translation>(entity) //(Entity entity)

		                if (boolean10 == False)
                            goto INSN_184717B83
                        endif

		                Unity.Entities.EntityManager entityManager21 = .EntityManager

		                System.Boolean boolean11 = .HasComponent<Unity.Transforms.Translation>()

		                if (boolean11 == False)
                            goto INSN_184717B83
                        endif

		                Unity.Entities.EntityManager entityManager22 = .EntityManager
		                ulong local100 = 0

		                Unity.Entities.EntityManager entityManager23 = .EntityManager

		                Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local100) //(Entity entity)
		                  = componentData3.

		                .SetComponentData<Unity.Transforms.Translation>()

		                INSN_184717B83:

		                Unity.Entities.EntityManager entityManager24 = .EntityManager

		                System.Boolean boolean12 = .HasComponent<ProjectM.DisabledDueToNoPlayersInRange>()

		                if (boolean12 == False)
                            goto INSN_184717CB4
                        endif

		                Unity.Entities.EntityManager entityManager25 = .EntityManager

		                System.Boolean boolean13 = .HasComponent<Unity.Entities.Disabled>(entity) //(Entity entity)

		                if (boolean13 != False)
                            goto INSN_184717CD4
                        endif

		                Unity.Entities.EntityManager entityManager26 = .EntityManager

		                Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		                Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()
		                ulong local113 = 0

		                ..ctor(componentType5, componentType6) //(ComponentType a, ComponentType b)

		                .AddComponents()

		                INSN_184717CB4:
		                return

		                INSN_184717CD4:

		                Unity.Entities.EntityManager entityManager27 = .EntityManager

		                System.Boolean boolean14 = .AddComponent<ProjectM.WasDisabledBeforeNoPlayersInRange>(entity) //(Entity entity)
		            endif
                    

		            Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()

		            Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		            ulong local121 = 0

		            ..ctor(componentType7, componentType8) //(ComponentType a, ComponentType b)

		            .AddComponent()

		            System.String nameAndPrefabGuid3 = .GetNameAndPrefabGuid(entity) //(Entity entity)

		            System.String nameAndPrefabGuid4 = .GetNameAndPrefabGuid()

		            System.String string2 = System.String.Concat(nameAndPrefabGuid3, " is trying to attach to parent: ", nameAndPrefabGuid4, " but parent is part of a SubScene, which causes crashes unless we implement support for it.") //(String str0, String str1, String str2, String str3)
		        else

		            System.String nameAndPrefabGuid5 = .GetNameAndPrefabGuid(entity) //(Entity entity)
		        else

		            Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()

		            Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		            ulong local133 = 0

		            ..ctor(componentType9, componentType10) //(ComponentType a, ComponentType b)

		            .AddComponent()

		            Unity.Entities.EntityManager entityManager28 = .EntityManager

		            System.Boolean boolean15 = .HasComponent<ProjectM.Buff>(entity) //(Entity entity)

		            if (boolean15 == False)

		                System.String nameAndPrefabGuid6 = .GetNameAndPrefabGuid(entity) //(Entity entity)
		            else

		                System.String nameAndPrefabGuid7 = .GetNameAndPrefabGuid(entity) //(Entity entity)
		            endif
                    

		            System.String string3 = System.String.Concat(nameAndPrefabGuid7, " is trying to attach to Entity.Null. This is a buff, so we have tried to sync a buff that should be server only. Check the prefab for errors.") //(String str0, String str1)
		        endif
                

		        UnityEngine.Debug.LogError(string3) //(Object message)
		    endif
            

		    Unity.Entities.EntityManager entityManager29 = .EntityManager

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager29, entity, 21) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AttachSystemBase/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AttachSystemBase/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Attach attach = .For()

		ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystemBase/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AttachSystemBase componentSystem, ProjectM.AttachSystemBase/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return


