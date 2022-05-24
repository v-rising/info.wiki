Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AimPreviewProjectileCursor& projectilePreview, ProjectM.EntityOwner& entityOwner, ProjectM.AimPreview& aimPreview)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Projectile>(local7) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.EntityAimData>()

		    if (boolean2 != False)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager3 = .EntityManager

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		                projectilePreview.LineSequenceState = sequenceState
		            endif
                    

		            if (projectilePreview.ShowCircle == local6)
                        goto INSN_181BDC7D8
                    endif

		            System.Boolean isEmpty2 = .IsEmpty

		            if (isEmpty2 == False)
                        goto INSN_181BDC7D1
                    endif

		            [instruction error - managed method being called is null]

		            System.Boolean boolean4 = .TryGetValue()

		            if (boolean4 == False)
                        goto INSN_181BDC7D1
                    endif

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		            projectilePreview.CircleSequenceState = sequenceState2

		            INSN_181BDC7D1:

		            INSN_181BDC7D8:
		            ulong local27 = 0

		            Unity.Entities.EntityManager entityManager5 = .EntityManager

		            ProjectM.EntityAimData componentData = .GetComponentData<ProjectM.EntityAimData>(local27) //(Entity entity)
		            ulong local32 = 0

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            ProjectM.Projectile componentData2 = .GetComponentData<ProjectM.Projectile>(local32) //(Entity entity)
		            ulong local36 = 0

		            Unity.Entities.EntityManager entityManager7 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = .GetBuffer<ProjectM.HitColliderCast>(local36) //(Entity entity)

		            T item = .Item
		              = .
		            ulong local41 = 0

		            Unity.Entities.EntityManager entityManager8 = .EntityManager

		            Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local41) //(Entity entity)
		              = componentData3.
		            ulong local45 = 0

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		            System.Single single = float3.z

		            System.Single single2 = Unity.Mathematics.math.length()

		            if ( > single2)
                        goto INSN_181BDC9F2
                    endif

		            if ( <= single2)
                        goto INSN_181BDC9F2
                    endif

		            INSN_181BDC9F2:
		            ProjectM.SequenceState lineSequenceState = projectilePreview.LineSequenceState

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            System.Byte byte0014 = fixedString64.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		            ProjectM.SequenceState lineSequenceState2 = projectilePreview.LineSequenceState

		            Unity.Entities.EntityManager entityManager10 = .EntityManager

		            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString642.
		            System.Byte byte00142 = fixedString642.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		            ProjectM.SequenceState lineSequenceState3 = projectilePreview.LineSequenceState

		            Unity.Entities.EntityManager entityManager11 = .EntityManager

		            Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString643.
		            System.Byte byte00143 = fixedString643.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		            ProjectM.SequenceState circleSequenceState = projectilePreview.CircleSequenceState

		            Unity.Entities.EntityManager entityManager12 = .EntityManager

		            Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString644.
		            System.Byte byte00144 = fixedString644.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		            ProjectM.SequenceState circleSequenceState2 = projectilePreview.CircleSequenceState

		            Unity.Entities.EntityManager entityManager13 = .EntityManager

		            Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString645.

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.AimPreview aimPreview = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_projectilePreview._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_entityOwner._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem componentSystem, ProjectM.Gameplay.Systems.AimPreviewProjectileCursorSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return


