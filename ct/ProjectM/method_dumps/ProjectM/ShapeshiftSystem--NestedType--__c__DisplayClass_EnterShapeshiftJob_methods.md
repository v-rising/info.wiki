Type: <>c__DisplayClass_EnterShapeshiftJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EnterShapeshiftEvent& enterShapeshift, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 88 = 88

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		System.Boolean boolean = ProjectM.ProgressionUtility.HasUnlockedShapeshift()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean2 = .HasComponent<ProjectM.AttachedBuffer>(character) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.AbilityGroupStartAbilitiesBuffer>(local4) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupStartAbilitiesBuffer> buffer = .GetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>()

		                System.Int32 length = .Length

		                if (length == 0)
                            goto INSN_181C1B995
                        endif
		                ulong local27 = 0

		                ProjectM.AbilityGroupStartAbilitiesBuffer item = .Item
		                ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = this.prefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem2._PrefabGuidToEntityMap
		                ProjectM.PrefabGUID local31 = item.PrefabGUID

		                System.Boolean boolean5 = .TryGetValue(local31, local4) //(TKey key, TValue& item)

		                if (boolean5 == False)
                            goto INSN_181C1B995
                        endif
		                ulong local33 = 0

		                [instruction error - managed method being called is null]
		                ulong local34 = 0

		                [instruction error - managed method being called is null]

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                System.Boolean boolean6 = .HasComponent<ProjectM.AbilitySpawnPrefabOnCast>(local4) //(Entity entity)

		                if (boolean6 != False)

		                    Unity.Entities.EntityManager entityManager6 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AbilitySpawnPrefabOnCast> buffer2 = .GetBuffer<ProjectM.AbilitySpawnPrefabOnCast>()

		                    T item2 = .Item
		                endif
                        

		                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer3 = .GetBuffer<ProjectM.AttachedBuffer>()

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean7 = .MoveNext()

		                if (boolean7 == False)
                            goto INSN_181C1B6A0
                        endif

		                T current = .Current
		                  = .

		                Unity.Entities.EntityManager entityManager8 = .EntityManager

		                System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                if (boolean8 == False)
                            goto INSN_181C1B430
                        endif

		                if ( == 0)
                            goto INSN_181C1B4DC
                        endif

		                [instruction error - managed method being called is null]

		                INSN_181C1B4DC:

		                Unity.Entities.EntityManager entityManager9 = .EntityManager

		                System.Boolean boolean9 = .HasComponent<ProjectM.ShapeshiftImpairBuff>()

		                if (boolean9 == False)
                            goto INSN_181C1B430
                        endif

		                Unity.Entities.EntityManager entityManager10 = .EntityManager

		                ProjectM.ShapeshiftImpairBuff componentData = .GetComponentData<ProjectM.ShapeshiftImpairBuff>()
		                System.Int32 conditionId = componentData.ConditionId
		                System.Int32 conditionId2 = componentData.ConditionId

		                System.Boolean boolean10 = .CheckConditionGroup()

		                if (boolean10 == False)
                            goto INSN_181C1B430
                        endif

		                Unity.Entities.EntityManager entityManager11 = .EntityManager
		                Unity.Entities.Entity character2 = fromCharacter.Character

		                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		                  = componentData2.

		                Unity.Entities.EntityManager entityManager12 = .EntityManager
		                  = .
		                Unity.Entities.Entity character3 = fromCharacter.Character
		                ProjectM.PrefabGUID errorSctType = this.errorSctType
		                EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		                ulong local81 = 0

		                Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                local4 += 1

		                INSN_181C1B6A0:
		                local4 += 1
		                ulong local88 = 0

		                .Dispose()

		                if (local4 != 0)
                            goto INSN_181C1BA1D
                        endif

		                if (local4 == 0)
                            goto INSN_181C1B72B
                        endif
		                System.Int32 -1 = 4294967295

		                if ( == 879)
                            goto INSN_181C1B945
                        endif

		                INSN_181C1B72B:
		                ulong local89 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (-1 != 0)
                            goto INSN_181C1B968
                        endif

		                Unity.Entities.EntityManager entityManager13 = local58.EntityManager

		                System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		                if (boolean11 == False)
                            goto INSN_181C1B78C
                        endif
		                ulong local94 = 0

		                if (local94 >= )
                            goto INSN_181C1B945
                        endif

		                INSN_181C1B78C:

		                Unity.Entities.EntityManager entityManager14 = entityManager13.EntityManager

		                ProjectM.AbilityBar_Shared componentData3 = .GetComponentData<ProjectM.AbilityBar_Shared>()
		                System.Single _Value = componentData3.WeaponCooldownModifier._Value
		                System.UInt16 _Identifier = componentData3.SpellCooldownModifier._Identifier

		                Unity.Entities.EntityManager entityManager15 = .EntityManager

		                .SetComponentData<ProjectM.AbilityBar_Shared>()

		                Unity.Entities.EntityManager entityManager16 = .EntityManager

		                System.Boolean boolean12 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()
		            endif
                    
		            return

		            INSN_181C1B968:

		            if (enterShapeshift.ExitOnSameForm == False)
                        goto INSN_181C1B945
                    endif

		            Unity.Entities.EntityManager entityManager17 = .EntityManager

		            ProjectM.Shared.DestroyUtility.Destroy()

		            INSN_181C1B995:

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_181C1BA1D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	System.Void ReadFromDisplayClass(ProjectM.ShapeshiftSystem/<>c__DisplayClass9_0& displayClass)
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

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	System.Void WriteToDisplayClass(ProjectM.ShapeshiftSystem/<>c__DisplayClass9_0& displayClass)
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

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.EnterShapeshiftEvent enterShapeshiftEvent = .For()

		T t = .For()

		ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob <>c__DisplayClass_EnterShapeshiftJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_EnterShapeshiftJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_enterShapeshift._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob
	System.Void ScheduleTimeInitialize(ProjectM.ShapeshiftSystem componentSystem, ProjectM.ShapeshiftSystem/<>c__DisplayClass9_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return


