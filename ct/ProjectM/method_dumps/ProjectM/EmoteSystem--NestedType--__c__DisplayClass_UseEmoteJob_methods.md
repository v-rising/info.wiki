Type: <>c__DisplayClass_UseEmoteJob


	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UseEmoteEvent& evt, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(character) //(Entity entity)

		if (boolean != False)
		    ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>(entityManager2, local4, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.VBloodEmoteData>(local4) //(Entity entity)

		            if (boolean4 != False)
		                ulong local19 = 0

		                ProjectM.AbilityGroupStartAbilitiesBuffer item = .Item
		                ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = this.prefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem2._PrefabGuidToEntityMap
		                ProjectM.PrefabGUID local23 = item.PrefabGUID

		                Unity.Entities.Entity item2 = .Item
		                ulong local25 = 0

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

		                                ProjectM.ShapeshiftImpairBuff componentData = .GetComponentData<ProjectM.ShapeshiftImpairBuff>()
		                                System.Int32 conditionId = componentData.ConditionId
		                                System.Int32 conditionId2 = componentData.ConditionId

		                                System.Boolean boolean9 = .CheckConditionGroup()

		                                if (boolean9 != False)

		                                    Unity.Entities.EntityManager entityManager10 = .EntityManager
		                                    Unity.Entities.Entity character2 = fromCharacter.Character

		                                    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		                                      = componentData2.

		                                    Unity.Entities.EntityManager entityManager11 = .EntityManager
		                                      = .
		                                    Unity.Entities.Entity character3 = fromCharacter.Character
		                                    ProjectM.PrefabGUID errorSctType = this.errorSctType
		                                    EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		                                    ulong local72 = 0

		                                    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                                    local4 += 1
		                                else
		                                    local4 += 1
		                                endif
                                        

		                                .Dispose()

		                                if (local4 != 0)
                                            goto INSN_181C3C663
                                        endif

		                                if (local4 == 0)
                                            goto INSN_181C3C422
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( == 711)
                                            goto INSN_181C3C5F5
                                        endif
		                            endif
                                    
		                            ulong local80 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (boolean5 != False)
                                        goto INSN_181C3C618
                                    endif

		                            Unity.Entities.EntityManager entityManager12 = .EntityManager

		                            ProjectM.AbilityBar_Shared componentData3 = .GetComponentData<ProjectM.AbilityBar_Shared>()

		                            Unity.Entities.EntityManager entityManager13 = .EntityManager

		                            .SetComponentData<ProjectM.AbilityBar_Shared>()

		                            Unity.Entities.EntityManager entityManager14 = .EntityManager
		                            ProjectM.PrefabCollectionSystem prefabCollectionSystem3 = this.prefabCollectionSystem
		                            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = prefabCollectionSystem3._PrefabGuidToEntityMap

		                            System.Boolean boolean10 = ProjectM.AbilityUtilitiesServer.ValidateAbilityExists()
		                        endif
                                
		                        return

		                        INSN_181C3C618:

		                        if (evt.ExitOnSameForm == False)
                                    goto INSN_181C3C5F5
                                endif
		                        ulong local107 = 0

		                        Unity.Entities.EntityManager entityManager15 = .EntityManager
		                        ulong local110 = 0

		                        ProjectM.Shared.DestroyUtility.Destroy(entityManager15, local107, local110) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_181C3C663:



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	System.Void ReadFromDisplayClass(ProjectM.EmoteSystem/<>c__DisplayClass9_0& displayClass)
		this.<>4__this = constant1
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

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	System.Void WriteToDisplayClass(ProjectM.EmoteSystem/<>c__DisplayClass9_0& displayClass)
		displayClass.<>4__this = constant1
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

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.UseEmoteEvent useEmoteEvent = .For()

		T t = .For()

		ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob <>c__DisplayClass_UseEmoteJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_UseEmoteJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)

		if (constant1 == 0)
		endif
        
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_evt._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EmoteSystem/ProjectM.<>c__DisplayClass_UseEmoteJob
	System.Void ScheduleTimeInitialize(ProjectM.EmoteSystem componentSystem, ProjectM.EmoteSystem/<>c__DisplayClass9_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return


