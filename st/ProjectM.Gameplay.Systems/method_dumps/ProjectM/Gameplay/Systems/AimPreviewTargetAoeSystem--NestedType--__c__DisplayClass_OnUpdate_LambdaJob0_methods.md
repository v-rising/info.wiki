Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AimPreviewTargetAoE& aoePreview, ProjectM.EntityOwner& entityOwner, ProjectM.AimPreview& aimPreview)
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.EntityAimData componentData = .GetComponentData<ProjectM.EntityAimData>()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.TargetAoE componentData2 = .GetComponentData<ProjectM.TargetAoE>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData3.

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Rotation componentData4 = .GetComponentData<Unity.Transforms.Rotation>()
		Unity.Mathematics.Random random = this.random

		Unity.Mathematics.float3 float3 = .CalculateEndPosition()
		System.Single single = float3.z

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = .GetBuffer<ProjectM.HitColliderCast>()
		ulong local34 = 0

		T item = .Item
		  = .

		if (aoePreview.ShowArc != local6)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = .TryGetValue(isEmpty, local34) //(TKey key, TValue& item)

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager6, entity, local34, local6) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		            aoePreview.ArcSequenceState = sequenceState
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_18075585E
                endif
		        ProjectM.SequenceState arcSequenceState = aoePreview.ArcSequenceState

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.SequenceState arcSequenceState2 = aoePreview.ArcSequenceState

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        ProjectM.SequenceState arcSequenceState3 = aoePreview.ArcSequenceState

		        Unity.Entities.EntityManager entityManager9 = .EntityManager

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        ProjectM.SequenceState arcSequenceState4 = aoePreview.ArcSequenceState

		        Unity.Entities.EntityManager entityManager10 = .EntityManager

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()

		        INSN_18075585E:
		    endif
            

		    System.Boolean isEmpty3 = .IsEmpty

		    if (isEmpty3 == False)
                goto INSN_1807558CA
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .TryGetValue(isEmpty3, local34) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_1807558CA
            endif

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence(entityManager11, entity, local34, local6) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		    aoePreview.CircleSequenceState = sequenceState2

		    INSN_1807558CA:

		    System.Boolean isEmpty4 = .IsEmpty

		    if (isEmpty4 != False)
                goto INSN_180755A34
            endif
		    ProjectM.SequenceState circleSequenceState = aoePreview.CircleSequenceState

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString645.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		    ProjectM.SequenceState circleSequenceState2 = aoePreview.CircleSequenceState

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString646.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()
		    ProjectM.SequenceState circleSequenceState3 = aoePreview.CircleSequenceState

		    Unity.Entities.EntityManager entityManager14 = .EntityManager

		    Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString647.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		    INSN_180755A34:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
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
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		this.mapData = broadphase
		this.mapData = collisionWorld
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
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
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		displayClass.mapData = broadphase
		displayClass.mapData = collisionWorld
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.EntityOwner entityOwner = .For()

		ProjectM.AimPreview aimPreview = .For()

		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_aoePreview._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_entityOwner._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem componentSystem, ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem/<>c__DisplayClass6_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return


