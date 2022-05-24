Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.FromCharacter& fromCharacter, ProjectM.Network.BecomeObserverEvent& toggleEvent)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 376
		ulong local8 = 0

		Unity.Entities.EntityManager local9 = .EntityManager
		Unity.Entities.Entity local10 = fromCharacter.Character

		System.Boolean local11 = .HasComponent<ProjectM.VampireTag>(local10) //(Entity entity)

		if (local11 != False)
		    ulong local12 = 0

		    Unity.Entities.EntityManager local13 = .EntityManager
		    Unity.Entities.Entity local14 = fromCharacter.Character

		    System.Boolean local15 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>(local13, local14, local4) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (local15 != False)

		        System.Int32 local16 = .Length

		        if (local16 > 0)
		            ulong local17 = 0

		            Unity.Entities.EntityManager local18 = .EntityManager

		            T local19 = .Item
		              = .

		            System.Boolean local20 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		            if (local20 != False)
		                ulong local21 = 0
		                System.Int64 local22 = 0x49E25A0

		                [instruction error - managed method being called is null]

		                if (local20 == False)
		                    ulong local23 = 0
		                    System.Int64 local24 = 0x7011F266

		                    [instruction error - managed method being called is null]

		                    if (local20 == False)
                                goto INSN_184718583
                            endif
		                endif
                        
		                ulong local25 = 0

		                Unity.Entities.EntityManager local26 = .EntityManager

		                T local27 = .Item
		                  = .

		                System.Boolean local28 = .AddComponent<Unity.Entities.DestroyTag>()
		                ulong local29 = 0

		                Unity.Entities.EntityManager local30 = .EntityManager
		                Unity.Entities.Entity local31 = fromCharacter.Character

		                Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> local32 = .GetBuffer<ProjectM.AttachedBuffer>()
		            endif
                    
		            local5 += 1

		            System.Int32 local34 = .Length
		        endif
                

		        if (constant49 == 1)
                    goto INSN_1847185B5
                endif

		        if (constant49 != 2)
                    goto INSN_1847185BA
                endif
		        System.Int64 local35 = 0x49E25A0

		        INSN_1847185B5:
		        System.Int64 local36 = 0x7011F266

		        INSN_1847185BA:
		        ulong local37 = 0

		        Unity.Entities.EntityManager local38 = .EntityManager
		        Unity.Entities.Entity local39 = fromCharacter.Character

		        System.Boolean local40 = .AddComponent<ProjectM.Tiles.DisabledTileModel>(local39) //(Entity entity)

		        System.Boolean local41 = .TryGetValue(local36, local5) //(TKey key, TValue& item)

		        if (local41 == False)
                    goto INSN_184718706
                endif
		        Unity.Entities.Entity local42 = fromCharacter.Character
		        EntityCommandBufferSafe local43 = this.spawnCommandBuffer
		        ulong local44 = 0
		        EntityCommandBufferSafe local45 = this.destroyCommandBuffer
		        ulong local46 = 0

		        ProjectM.BuffUtility/GetBuffComponentsFuncs local47 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		        System.Int64 local48 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BecomeObserverSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BecomeObserverSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.Network.BecomeObserverEvent becomeObserverEvent = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_fromCharacter._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BecomeObserverSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BecomeObserverSystem componentSystem, ProjectM.BecomeObserverSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return


