Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CombatMusicListener_Client& listenerClient, ProjectM.CombatMusicListener_Shared& listenerShared)
		System.Boolean playOutro = listenerShared.PlayOutro
		ulong local5 = 0
		this.fmodPlayOutro = playOutro

		[instruction error - managed method being called is null]
		ulong local7 = 0

		[instruction error - managed method being called is null]

		if (playOutro == False)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		        ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.CombatMusicSource_Client componentData = .GetComponentData<ProjectM.CombatMusicSource_Client>(local5) //(Entity entity)
		    else
		    endif
            

		    [instruction error - managed method being called is null]

		    if (playOutro != False)
                goto INSN_180AC981E
            endif

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
                goto INSN_180AC980A
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .TryGetValue(isEmpty, local5) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_180AC980A
            endif
		    ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		    ulong local21 = 0
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    listenerClient.ActiveSequenceState = sequenceState

		    INSN_180AC980A:
		    return

		    INSN_180AC981E:
		      = local21.

		    entityManager2.DestroyActiveSequenceIfExists(local5) //(CombatMusicListener_Client& client)
		    local5.m_value = playOutro
		endif
        
		listenerClient.PreviousSequenceGuid = playOutro
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this3 = this.<>4__this

		<>4__this3.DestroyActiveSequenceIfExists(listenerClient) //(CombatMusicListener_Client& client)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Client/<>c__DisplayClass4_0& displayClass)
		this.fmodPlayOutro = constant1
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CombatMusicSystem_Client/<>c__DisplayClass4_0& displayClass)
		displayClass.fmodPlayOutro = constant1
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.CombatMusicListener_Shared combatMusicListener_Shared = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_listenerClient._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicSystem_Client/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CombatMusicSystem_Client componentSystem, ProjectM.Gameplay.Systems.CombatMusicSystem_Client/<>c__DisplayClass4_0& displayClass)
		this.fmodPlayOutro = constant1
		ProjectM.Gameplay.Systems.CombatMusicSystem_Client <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return


