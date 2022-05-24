Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AimPreviewDash& dashPreview, ProjectM.EntityOwner& entityOwner, ProjectM.AimPreview& aimPreview)
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = this.TryGetValue(isEmpty, local6) //(TKey key, TValue& item)

		    if (boolean != False)
		        ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager, entity, local6, local6) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		        dashPreview.LineSequenceState = sequenceState
		    endif
            
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this2 = this.<>4__this
		    ulong local16 = 0

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.EntityAimData componentData = <>4__this2.GetComponentData<ProjectM.EntityAimData>(local16) //(Entity entity)
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this3 = this.<>4__this
		    ulong local22 = 0

		    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    ProjectM.Dash componentData2 = <>4__this3.GetComponentData<ProjectM.Dash>(local22) //(Entity entity)
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this4 = this.<>4__this
		    ulong local27 = 0

		    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		    Unity.Transforms.Translation componentData3 = <>4__this4.GetComponentData<Unity.Transforms.Translation>(local27) //(Entity entity)
		      = componentData3.

		    System.Boolean boolean2 = <>4__this4.TryGetAimDirectionPlane()

		    if (boolean2 == False)
                goto INSN_1806A79A6
            endif

		    INSN_1806A79A6:
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		    Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString642.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		    ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		    Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString643.

		    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.AimPreviewDashSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.AimPreviewDashSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.AimPreview aimPreview = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_dashPreview._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_entityOwner._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewDashSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.AimPreviewDashSystem componentSystem, ProjectM.Gameplay.Systems.AimPreviewDashSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Gameplay.Systems.AimPreviewDashSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


