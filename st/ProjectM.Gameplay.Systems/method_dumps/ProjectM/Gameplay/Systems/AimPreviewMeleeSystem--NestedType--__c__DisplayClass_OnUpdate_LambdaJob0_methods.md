Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AimPreviewMelee& meleePreview, ProjectM.EntityOwner& entityOwner, ProjectM.AimPreview& aimPreview)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.EntityInput componentData = .GetComponentData<ProjectM.EntityInput>(local7) //(Entity entity)
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = .GetBuffer<ProjectM.HitColliderCast>(local10) //(Entity entity)

		T item = .Item
		  = .
		  = .
		  = .
		ulong local15 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local15) //(Entity entity)
		  = componentData2.
		ulong local18 = 0

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>(local18) //(Entity entity)

		if (componentData3 != 0)

		    if (componentData3 == 1)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = .TryGetValue()

		            if (boolean != False)

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		                meleePreview.BoxSequenceState = sequenceState
		            endif
                    
		            ProjectM.SequenceState boxSequenceState = meleePreview.BoxSequenceState

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		            System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		            ProjectM.SequenceState boxSequenceState2 = meleePreview.BoxSequenceState

		            Unity.Entities.EntityManager entityManager7 = .EntityManager

		            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString642.
		            System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		            System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		            ProjectM.SequenceState boxSequenceState3 = meleePreview.BoxSequenceState

		            Unity.Entities.EntityManager entityManager8 = .EntityManager

		            Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString643.
		            System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		            System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		            ProjectM.SequenceState boxSequenceState4 = meleePreview.BoxSequenceState

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString644.
		            System.Byte byte00147 = fixedString644.bytes.offset0016.byte0014
		            System.Byte byte00148 = fixedString644.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()
		        endif
                
		        return
		    endif
            

		    System.Boolean isEmpty2 = .IsEmpty

		    if (isEmpty2 == False)
                goto INSN_1806A8080
            endif

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)
                goto INSN_1806A8080
            endif

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		    meleePreview.ConeSequenceState = sequenceState2

		    INSN_1806A8080:
		    ProjectM.SequenceState coneSequenceState = meleePreview.ConeSequenceState

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString645.
		    System.Byte byte00149 = fixedString645.bytes.offset0016.byte0014
		    System.Byte byte001410 = fixedString645.bytes.offset0032.byte0014

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		    ProjectM.SequenceState coneSequenceState2 = meleePreview.ConeSequenceState

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString646.
		    System.Byte byte001411 = fixedString646.bytes.offset0016.byte0014
		    System.Byte byte001412 = fixedString646.bytes.offset0032.byte0014

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		    ProjectM.SequenceState coneSequenceState3 = meleePreview.ConeSequenceState

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString647.
		    System.Byte byte001413 = fixedString647.bytes.offset0016.byte0014
		    System.Byte byte001414 = fixedString647.bytes.offset0032.byte0014

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.AimPreview aimPreview = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_meleePreview._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_entityOwner._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.AimPreviewMeleeSystem componentSystem, ProjectM.Gameplay.Systems.AimPreviewMeleeSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		return


