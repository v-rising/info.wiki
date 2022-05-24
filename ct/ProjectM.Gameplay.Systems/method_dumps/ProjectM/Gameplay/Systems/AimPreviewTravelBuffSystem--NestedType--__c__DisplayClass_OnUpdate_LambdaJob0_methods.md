Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AimPreviewTravelBuff& travelBuffPreview, ProjectM.EntityOwner& entityOwner, ProjectM.AimPreview& aimPreview)
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.EntityInput componentData = .GetComponentData<ProjectM.EntityInput>()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.TravelBuff componentData2 = .GetComponentData<ProjectM.TravelBuff>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.TravelBuffSpawn componentData3 = .GetComponentData<ProjectM.TravelBuffSpawn>()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData4.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Transforms.Rotation componentData5 = .GetComponentData<Unity.Transforms.Rotation>()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.MapCollision>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    ProjectM.MapCollision componentData6 = .GetComponentData<ProjectM.MapCollision>()
		endif
        
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		ulong local48 = 0

		Unity.Mathematics.float3 targetPositionFromInput = ProjectM.TravelBuff.GetTargetPositionFromInput()

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.CollisionRadius componentData7 = .GetComponentData<ProjectM.CollisionRadius>()

		if (travelBuffPreview.ShowArc == local6)
            goto INSN_181CD8E66
        endif

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
            goto INSN_181CD8C72
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = .TryGetValue()

		if (boolean2 == False)
            goto INSN_181CD8C72
        endif

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		travelBuffPreview.ArcSequenceState = sequenceState

		INSN_181CD8C72:

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
            goto INSN_181CD8E5F
        endif
		ProjectM.SequenceState arcSequenceState = travelBuffPreview.ArcSequenceState

		Unity.Entities.EntityManager entityManager10 = .EntityManager
		ulong local70 = 0

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>(arcSequenceState, entityManager10, local70, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)
		ProjectM.SequenceState arcSequenceState2 = travelBuffPreview.ArcSequenceState

		Unity.Entities.EntityManager entityManager11 = .EntityManager
		ulong local78 = 0

		Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString642.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>(arcSequenceState2, entityManager11, local78, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)
		ProjectM.SequenceState arcSequenceState3 = travelBuffPreview.ArcSequenceState

		Unity.Entities.EntityManager entityManager12 = .EntityManager
		ulong local86 = 0

		Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString643.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>(arcSequenceState3, entityManager12, local86, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)
		ProjectM.SequenceState arcSequenceState4 = travelBuffPreview.ArcSequenceState

		Unity.Entities.EntityManager entityManager13 = .EntityManager
		ulong local94 = 0

		Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString644.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>(arcSequenceState4, entityManager13, local94, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)

		INSN_181CD8E5F:

		INSN_181CD8E66:

		System.Boolean isEmpty3 = .IsEmpty

		if (isEmpty3 == False)
            goto INSN_181CD8ECB
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = .TryGetValue(isEmpty3, local94) //(TKey key, TValue& item)

		if (boolean3 == False)
            goto INSN_181CD8ECB
        endif

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence(entityManager14, entity, local94, local6) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		travelBuffPreview.CircleSequenceState = sequenceState2

		INSN_181CD8ECB:

		System.Boolean isEmpty4 = .IsEmpty

		if (isEmpty4 != False)
            goto INSN_181CD9033
        endif
		ProjectM.SequenceState circleSequenceState = travelBuffPreview.CircleSequenceState

		Unity.Entities.EntityManager entityManager15 = .EntityManager
		ulong local111 = 0

		Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString645.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>(circleSequenceState, entityManager15, local111, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)
		ProjectM.SequenceState circleSequenceState2 = travelBuffPreview.CircleSequenceState

		Unity.Entities.EntityManager entityManager16 = .EntityManager
		ulong local119 = 0

		Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString646.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>(circleSequenceState2, entityManager16, local119, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)
		ProjectM.SequenceState circleSequenceState3 = travelBuffPreview.CircleSequenceState

		Unity.Entities.EntityManager entityManager17 = .EntityManager
		ulong local127 = 0

		Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString647.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>(circleSequenceState3, entityManager17, local127, local6) //(SequenceState sequenceInstance, EntityManager entityManager, FixedString64& blackboardName, T value)

		INSN_181CD9033:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		this.mapData = collisionWorld
		this.mapData = constant3
		this.mapData = collisionWorld
		this.mapData = constant3
		this.mapData = collisionWorld
		this.mapData = constant3
		this.mapData = collisionWorld
		this.mapData = constant3
		this.mapData = collisionWorld
		this.mapData = constant3
		this.mapData = collisionWorld
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant3
		displayClass.mapData = collisionWorld
		displayClass.mapData = constant3
		displayClass.mapData = collisionWorld
		displayClass.mapData = constant3
		displayClass.mapData = collisionWorld
		displayClass.mapData = constant3
		displayClass.mapData = collisionWorld
		displayClass.mapData = constant3
		displayClass.mapData = collisionWorld
		displayClass.mapData = constant3
		displayClass.mapData = collisionWorld
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.EntityOwner entityOwner = .For()

		ProjectM.AimPreview aimPreview = .For()

		ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_travelBuffPreview._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_entityOwner._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem componentSystem, ProjectM.Gameplay.Systems.AimPreviewTravelBuffSystem/<>c__DisplayClass7_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


