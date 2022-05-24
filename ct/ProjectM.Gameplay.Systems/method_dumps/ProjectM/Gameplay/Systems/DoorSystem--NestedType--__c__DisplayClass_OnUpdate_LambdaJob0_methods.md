Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Door& door)
		ulong local3 = 0

		.AutoCloseDoorTimer(door) //(Door& door)
		System.Nullable`1<System.Boolean> lastOpenState = door.LastOpenState
		System.Boolean local6 = constant13 == lastOpenState

		if (lastOpenState == local6)
		    Unity.Entities.Entity lastSequenceEntity = door.LastSequenceEntity
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local6 != False)

		        Unity.Entities.EntityManager entityManager = .EntityManager
		        Unity.Entities.Entity lastSequenceEntity2 = door.LastSequenceEntity

		        System.Boolean boolean = .Exists(lastSequenceEntity2) //(Entity entity)

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = .EntityManager
		            Unity.Entities.Entity lastSequenceEntity3 = door.LastSequenceEntity
		            ulong local19 = 0

		            ProjectM.Shared.DestroyUtility.Destroy(entityManager2, lastSequenceEntity3, local19) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		        endif
                
		        ulong local20 = 0

		        [instruction error - managed method being called is null]
		        door.LastSequenceEntity = boolean
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (door.SkipNextSequence == local3)
                goto INSN_1819870A2
            endif
		    door.SkipNextSequence = local3

		    INSN_1819870A2:

		    if (constant22 == local3)
                goto INSN_18198733C
            endif

		    if (door.OpenLeftDoor != local3)
                goto INSN_181987148
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager
		    Unity.Entities.Entity openEntityRight = door.OpenEntityRight

		    System.Boolean boolean2 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityRight) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1819870FE
            endif
		    Unity.Entities.Entity openEntityRight2 = door.OpenEntityRight

		    .Enable(openEntityRight2) //(Entity entity)

		    INSN_1819870FE:

		    Unity.Entities.EntityManager entityManager4 = .EntityManager
		    Unity.Entities.Entity openEntityLeft = door.OpenEntityLeft

		    System.Boolean boolean3 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityLeft) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_1819871D6
            endif

		    INSN_181987148:

		    Unity.Entities.EntityManager entityManager5 = .EntityManager
		    Unity.Entities.Entity openEntityLeft2 = door.OpenEntityLeft

		    System.Boolean boolean4 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityLeft2) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_18198718D
            endif
		    Unity.Entities.Entity openEntityLeft3 = door.OpenEntityLeft

		    .Enable(openEntityLeft3) //(Entity entity)

		    INSN_18198718D:

		    Unity.Entities.EntityManager entityManager6 = .EntityManager
		    Unity.Entities.Entity openEntityRight3 = door.OpenEntityRight

		    System.Boolean boolean5 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityRight3) //(Entity entity)

		    if (boolean5 != False)
                goto INSN_1819871D6
            endif
		    Unity.Entities.Entity openEntityRight4 = door.OpenEntityRight

		    .Disable(openEntityRight4) //(Entity entity)

		    INSN_1819871D6:

		    Unity.Entities.EntityManager entityManager7 = .EntityManager
		    Unity.Entities.Entity closedEntity = door.ClosedEntity

		    System.Boolean boolean6 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(closedEntity) //(Entity entity)

		    if (boolean6 != False)
                goto INSN_18198721F
            endif
		    Unity.Entities.Entity closedEntity2 = door.ClosedEntity
		    ulong local49 = 0

		    .Disable(closedEntity2) //(Entity entity)

		    INSN_18198721F:

		    if ( == 0)
                goto INSN_181987333
            endif

		    if (door.OpenLeftDoor != local3)
                goto INSN_18198723C
            endif

		    INSN_18198723C:

		    T valueOrDefault = .GetValueOrDefault()

		    System.Boolean boolean7 = .TryGetValue(valueOrDefault, local49) //(TKey key, TValue& item)

		    if (boolean7 == False)
                goto INSN_181987333
            endif

		    Unity.Entities.EntityManager entityManager8 = .EntityManager
		    ulong local57 = 0

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local57) //(Entity entity)
		      = componentData.
		    ulong local60 = 0

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>(local60) //(Entity entity)

		    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    door.LastSequenceEntity = sequenceState

		    INSN_181987333:

		    if (constant65 != local3)
                goto INSN_181987527
            endif

		    INSN_18198733C:

		    Unity.Entities.EntityManager entityManager11 = .EntityManager
		    Unity.Entities.Entity closedEntity3 = door.ClosedEntity

		    System.Boolean boolean8 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(closedEntity3) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_181987385
            endif
		    Unity.Entities.Entity closedEntity4 = door.ClosedEntity

		    .Enable(closedEntity4) //(Entity entity)

		    INSN_181987385:

		    Unity.Entities.EntityManager entityManager12 = .EntityManager
		    Unity.Entities.Entity openEntityLeft4 = door.OpenEntityLeft

		    System.Boolean boolean9 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityLeft4) //(Entity entity)

		    if (boolean9 != False)
                goto INSN_1819873CE
            endif
		    Unity.Entities.Entity openEntityLeft5 = door.OpenEntityLeft

		    .Disable(openEntityLeft5) //(Entity entity)

		    INSN_1819873CE:

		    Unity.Entities.EntityManager entityManager13 = .EntityManager
		    Unity.Entities.Entity openEntityRight5 = door.OpenEntityRight

		    System.Boolean boolean10 = .HasComponent<ProjectM.Tiles.DisabledTileModel>(openEntityRight5) //(Entity entity)

		    if (boolean10 != False)
                goto INSN_181987417
            endif
		    Unity.Entities.Entity openEntityRight6 = door.OpenEntityRight
		    ulong local82 = 0

		    .Disable(openEntityRight6) //(Entity entity)

		    INSN_181987417:

		    if ( == 0)
                goto INSN_181987527
            endif

		    if (door.OpenLeftDoor != local3)
                goto INSN_181987434
            endif

		    INSN_181987434:

		    T valueOrDefault2 = .GetValueOrDefault()

		    System.Boolean boolean11 = .TryGetValue(valueOrDefault2, local82) //(TKey key, TValue& item)

		    if (boolean11 == False)
                goto INSN_181987527
            endif

		    Unity.Entities.EntityManager entityManager14 = .EntityManager
		    ulong local90 = 0

		    Unity.Entities.EntityManager entityManager15 = .EntityManager

		    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local90) //(Entity entity)
		      = componentData3.
		    ulong local93 = 0

		    Unity.Entities.EntityManager entityManager16 = .EntityManager

		    Unity.Transforms.Rotation componentData4 = .GetComponentData<Unity.Transforms.Rotation>(local93) //(Entity entity)

		    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		    door.LastSequenceEntity = sequenceState2

		    INSN_181987527:

		    entityManager14..ctor()
		    door.LastOpenState = sequenceState2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.DoorSystem/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.DoorSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 88 = 88
		System.Int32 88 = 88

		ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .

		ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DoorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.DoorSystem componentSystem, ProjectM.Gameplay.Systems.DoorSystem/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return


