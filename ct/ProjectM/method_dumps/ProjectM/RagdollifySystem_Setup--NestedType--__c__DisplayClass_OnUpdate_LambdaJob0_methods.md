Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RagdollDriver& ragdollDriver, ProjectM.RagdollCreateData& ragdollCreateData)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Hybrid.HybridModelUser componentData = .GetComponentData<ProjectM.Hybrid.HybridModelUser>(local6) //(Entity entity)
		System.Single timeSinceLastSeen = componentData.TimeSinceLastSeen

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.HybridRagdollComponent componentObject = .GetComponentObject<ProjectM.HybridRagdollComponent>()
		ragdollDriver.DrivenEntity = constant32
		System.Single time = this.time
		ragdollDriver.SpawnTime = time
		ulong local14 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement> buffer = .GetBuffer<ProjectM.RagdollBoneEntityElement>(local14) //(Entity entity)
		Unity.Mathematics.Random random = this.random
		System.UInt32 local18 = random.state
		this.random = local18
		System.Int64 local19 = random * 0x7FFFFFFE
		local19 += 1
		UnityEngine.Animator animator = componentObject.Animator
		ulong local23 = 0

		animator.enabled = local23
		UnityEngine.Transform[] boneTransforms = componentObject.BoneTransforms
		System.Int32 length = boneTransforms.Length

		if (local5 < length)
		    UnityEngine.Transform transform = boneTransforms[local5]

		    ProjectM.RagdollBoneEntityElement item = .Item
		    ulong local28 = 0

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local28) //(Entity entity)

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    .SetComponentData<Unity.Transforms.Translation>()
		    ulong local37 = 0

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>(local37) //(Entity entity)

		    UnityEngine.Quaternion rotation = .rotation

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    .SetComponentData<Unity.Transforms.Rotation>()

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    System.Boolean boolean = .AddComponentData<ProjectM.EntityOwner>()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    Unity.Physics.PhysicsCollider componentData4 = .GetComponentData<Unity.Physics.PhysicsCollider>()

		    Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = ProjectM.RagdollifySystem_Setup.CloneCollider()

		    Unity.Physics.Collider value = .Value

		    [instruction error - managed method being called is null]
		      = value.

		    Unity.Physics.Collider value2 = .Value

		    value2.set_Filter()

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    .SetComponentData<Unity.Physics.PhysicsCollider>()

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    System.Boolean boolean2 = .AddComponentData<ProjectM.RagdollPhysicsColliderState>()
		    ulong local64 = 0

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement> buffer2 = .GetBuffer<ProjectM.RagdollBoneEntityElement>(local64) //(Entity entity)
		    local5 += 1
		endif
        

		System.Boolean boolean3 = .HasSingleton<ProjectM.LocalRagdollImpulse>()

		if (boolean3 != False)
            goto INSN_181A36DDA
        endif

		INSN_181A36DDA:

		ProjectM.LocalRagdollImpulse singleton = .GetSingleton<ProjectM.LocalRagdollImpulse>()
		  = singleton.

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_181A36EA2
        endif

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		ProjectM.RagdollBoneEntityElement item2 = .Item

		Unity.Physics.PhysicsMass componentData5 = .GetComponentData<Unity.Physics.PhysicsMass>(local5) //(Entity entity)
		local5 += 1

		System.Int32 length3 = .Length

		INSN_181A36EA2:

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_181A37009
        endif

		ProjectM.RagdollBoneEntityElement item3 = .Item
		ulong local80 = 0

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		Unity.Transforms.Translation componentData6 = .GetComponentData<Unity.Transforms.Translation>(local80) //(Entity entity)
		ulong local83 = 0

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		Unity.Physics.PhysicsVelocity componentData7 = .GetComponentData<Unity.Physics.PhysicsVelocity>(local83) //(Entity entity)

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		.SetComponentData<Unity.Physics.PhysicsVelocity>()
		local5 += 1

		System.Int32 length5 = .Length

		INSN_181A37009:

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		.AddComponentObject(entity, componentObject) //(Entity entity, Object componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RagdollifySystem_Setup/<>c__DisplayClass1_0& displayClass)
		this.<>4__this = constant1
		System.Single time = displayClass.time
		this.time = time
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RagdollifySystem_Setup/<>c__DisplayClass1_0& displayClass)
		displayClass.<>4__this = constant1
		System.Single time = this.time
		displayClass.time = time
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()
		  = .

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_ragdollDriver._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RagdollifySystem_Setup componentSystem, ProjectM.RagdollifySystem_Setup/<>c__DisplayClass1_0& displayClass)
		this.<>4__this = constant1
		System.Single time = displayClass.time
		this.time = time
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return


