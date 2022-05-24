Type: <>c__DisplayClass_ActivateVBloodAbilityJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ActivateVBloodAbilityEvent& activateVBloodAbility, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		ProjectM.ServerHostData _ServerHostData = serverBootstrapSystem._ServerHostData
		ProjectM.PrefabGUID vampirePvPBuff = _ServerHostData.VampirePvPBuff
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = ProjectM.BuffUtility.HasBuff(entityManager, character, vampirePvPBuff) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.UnlockedAbilityElement>()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer = .GetBuffer<ProjectM.UnlockedAbilityElement>()

		            System.Int32 length = .Length

		            if (length > 0)

		                ProjectM.UnlockedAbilityElement item = .Item
		                ProjectM.PrefabGUID local27 = item.UnlockedAbility

		                [instruction error - managed method being called is null]

		                if (item != 0)
		                    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		                    System.Boolean primarySlot = activateVBloodAbility.PrimarySlot

		                    ProjectM.ApplyVBloodAbilityResult applyVBloodAbilityResult = ProjectM.VBloodAbilityUtilities.TryApplyVBloodAbility()
		                endif
                        

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer2 = .GetBuffer<ProjectM.UnlockedAbilityElement>()
		                local5 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		displayClass.serverBootstrapSystem = serverBootstrapSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.ActivateVBloodAbilityEvent activateVBloodAbilityEvent = .For()

		T t = .For()

		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob <>c__DisplayClass_ActivateVBloodAbilityJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ActivateVBloodAbilityJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_activateVBloodAbility._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ActivateVBloodAbilityJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem componentSystem, ProjectM.Gameplay.Systems.ActivateVBloodAbilitySystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return


