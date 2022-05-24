Type: <>c__DisplayClass_EnterDefaultActionsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UseDefaultActionEvent& defaultAction, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = ProjectM.ProgressionUtility.HasUnlockedShapeshift()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean2 = .HasComponent<ProjectM.AttachedBuffer>(character) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap

		        System.Boolean boolean3 = .TryGetValue(character, local4) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>(entityManager3, local4, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		            if (boolean4 != False)
		                ulong local21 = 0

		                ProjectM.AbilityGroupStartAbilitiesBuffer item = .Item
		                ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = this.prefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem2._PrefabGuidToEntityMap
		                ProjectM.PrefabGUID local25 = item.PrefabGUID

		                Unity.Entities.Entity item2 = .Item
		                ulong local27 = 0

		                [instruction error - managed method being called is null]

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.AbilitySpawnPrefabOnCast>(item2) //(Entity entity)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager5 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AbilitySpawnPrefabOnCast> buffer = .GetBuffer<ProjectM.AbilitySpawnPrefabOnCast>()

		                    T item3 = .Item

		                    Unity.Entities.EntityManager entityManager6 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = .GetBuffer<ProjectM.AttachedBuffer>()

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                    System.Boolean boolean6 = .MoveNext()

		                    if (boolean6 != False)

		                        T current = .Current
		                          = .

		                        Unity.Entities.EntityManager entityManager7 = .EntityManager

		                        System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                        if (boolean7 != False)

		                            [instruction error - managed method being called is null]

		                            Unity.Entities.EntityManager entityManager8 = .EntityManager

		                            System.Boolean boolean8 = .HasComponent<ProjectM.ShapeshiftImpairBuff>()

		                            if (boolean8 != False)

		                                Unity.Entities.EntityManager entityManager9 = .EntityManager
		                                Unity.Entities.Entity character2 = fromCharacter.Character

		                                System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.CanFly>(entityManager9, character2, local5) //(EntityManager entityManager, Entity entity, T& component)

		                                if (boolean9 == False)
                                            goto INSN_184754C82
                                        endif

		                                System.Boolean boolean10 = ProjectM.ModifiableBool.op_Implicit(local5) //(ModifiableBool e)

		                                if (boolean10 == False)

		                                    INSN_184754C82:

		                                    Unity.Entities.EntityManager entityManager10 = .EntityManager

		                                    ProjectM.ShapeshiftImpairBuff componentData = .GetComponentData<ProjectM.ShapeshiftImpairBuff>()
		                                    System.Int32 conditionId = componentData.ConditionId
		                                    System.Int32 conditionId2 = componentData.ConditionId

		                                    System.Boolean boolean11 = .CheckConditionGroup()

		                                    if (boolean11 != False)

		                                        Unity.Entities.EntityManager entityManager11 = .EntityManager
		                                        Unity.Entities.Entity character3 = fromCharacter.Character

		                                        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		                                          = componentData2.

		                                        Unity.Entities.EntityManager entityManager12 = .EntityManager
		                                          = .
		                                        Unity.Entities.Entity character4 = fromCharacter.Character
		                                        ProjectM.PrefabGUID errorSctType = this.errorSctType
		                                        EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		                                        ulong local80 = 0

		                                        Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                                        local4 += 1
		                                    else
		                                        local4 += 1
		                                    endif
                                            

		                                    .Dispose()

		                                    if (local4 != 0)
                                                goto INSN_1847550E1
                                            endif

		                                    if (local4 == 0)
                                                goto INSN_184754E95
                                            endif
		                                    System.Int32 -1 = 4294967295

		                                    if ( == 769)
                                                goto INSN_184755070
                                            endif

		                                    INSN_184754E95:
		                                endif
                                        
		                                ulong local88 = 0

		                                [instruction error - managed method being called is null]

		                                [instruction error - managed method being called is null]

		                                if (boolean5 != False)
                                            goto INSN_184755093
                                        endif

		                                Unity.Entities.EntityManager entityManager13 = .EntityManager

		                                ProjectM.AbilityBar_Shared componentData3 = .GetComponentData<ProjectM.AbilityBar_Shared>()
		                                System.UInt16 _Identifier = componentData3.SpellCooldownModifier._Identifier

		                                Unity.Entities.EntityManager entityManager14 = .EntityManager

		                                .SetComponentData<ProjectM.AbilityBar_Shared>()

		                                Unity.Entities.EntityManager entityManager15 = .EntityManager
		                                ProjectM.PrefabCollectionSystem prefabCollectionSystem3 = this.prefabCollectionSystem
		                                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = prefabCollectionSystem3._PrefabGuidToEntityMap

		                                System.Boolean boolean12 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()
		                            endif
                                    
		                            return

		                            INSN_184755093:

		                            Unity.Entities.EntityManager entityManager16 = .EntityManager

		                            ProjectM.Shared.DestroyUtility.Destroy()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()
		                            throw new System.NullReferenceException()

		                            INSN_1847550E1:



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	System.Void ReadFromDisplayClass(ProjectM.DefaultActionsSystem/<>c__DisplayClass10_0& displayClass)
		this.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = displayClass.prefabCollectionSystem
		this.prefabCollectionSystem = prefabCollectionSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.Entity sctPrefab = displayClass.sctPrefab
		this.sctPrefab = sctPrefab
		ProjectM.PrefabGUID errorSctType = displayClass.errorSctType
		this.errorSctType = errorSctType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	System.Void WriteToDisplayClass(ProjectM.DefaultActionsSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		displayClass.prefabCollectionSystem = prefabCollectionSystem
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.Entity sctPrefab = this.sctPrefab
		displayClass.sctPrefab = sctPrefab
		ProjectM.PrefabGUID errorSctType = this.errorSctType
		displayClass.errorSctType = errorSctType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.UseDefaultActionEvent useDefaultActionEvent = .For()

		T t = .For()

		ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob <>c__DisplayClass_EnterDefaultActionsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_EnterDefaultActionsJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_defaultAction._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultActionsSystem/ProjectM.<>c__DisplayClass_EnterDefaultActionsJob
	System.Void ScheduleTimeInitialize(ProjectM.DefaultActionsSystem componentSystem, ProjectM.DefaultActionsSystem/<>c__DisplayClass10_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return


