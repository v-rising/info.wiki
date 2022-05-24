Type: PhysicsRubbleAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsRubbleAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Single dissolveDuration = this.DissolveDuration
		System.Single duration = this.Duration
		ulong local9 = 0

		System.Single single = UnityEngine.Mathf.Clamp(dissolveDuration, local9, dissolveDuration) //(Single value, Single min, Single max)
		ProjectM.Sequencer.SequenceField despawnSequence = this.DespawnSequence

		ProjectM.SequenceGUID sequenceGUID = despawnSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Physics.PhysicsRubble>()

		Unity.Entities.DynamicBuffer`1<ProjectM.EntityMatrixElement> dynamicBuffer = .AddBuffer<ProjectM.EntityMatrixElement>()
		System.Int64 local17 = 1

		UnityEngine.Rigidbody[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Rigidbody>(local17) //(Boolean includeInactive)
		System.Func`2<UnityEngine.Rigidbody,UnityEngine.Transform> <>9__3_0 = ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9__3_0

		if (<>9__3_0 == 0)
		    ProjectM.Physics.PhysicsRubbleAuthoring/<>c <>c = ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9
		    System.Func`2<UnityEngine.Rigidbody,UnityEngine.Transform> func = new System.Func`2<UnityEngine.Rigidbody,UnityEngine.Transform>()

		    func..ctor(<>c, {'<Convert>b__3_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<UnityEngine.Rigidbody> iEnumerable = System.Linq.Enumerable.Select<UnityEngine.Rigidbody, UnityEngine.Transform>(componentsInChildren, <>9__3_0) //(IEnumerable`1 source, Func`2 selector)
		System.Int64 local23 = 1

		Unity.Physics.Authoring.PhysicsBodyAuthoring[] componentsInChildren2 = base.GetComponentsInChildren<Unity.Physics.Authoring.PhysicsBodyAuthoring>(local23) //(Boolean includeInactive)
		System.Func`2<Unity.Physics.Authoring.PhysicsBodyAuthoring,UnityEngine.Transform> <>9__3_1 = ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9__3_1

		if (<>9__3_1 != 0)
            goto INSN_184A47E19
        endif
		ProjectM.Physics.PhysicsRubbleAuthoring/<>c <>c2 = ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9
		System.Func`2<Unity.Physics.Authoring.PhysicsBodyAuthoring,UnityEngine.Transform> func2 = new System.Func`2<Unity.Physics.Authoring.PhysicsBodyAuthoring,UnityEngine.Transform>()

		func2..ctor(<>c2, {'<Convert>b__3_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.Physics.PhysicsRubbleAuthoring/<>c.<>9 = func2

		INSN_184A47E19:

		System.Collections.Generic.IEnumerable`1<Unity.Physics.Authoring.PhysicsBodyAuthoring> iEnumerable2 = System.Linq.Enumerable.Select<Unity.Physics.Authoring.PhysicsBodyAuthoring, UnityEngine.Transform>(componentsInChildren2, func2) //(IEnumerable`1 source, Func`2 selector)

		System.Collections.Generic.IEnumerable`1<UnityEngine.Transform> iEnumerable3 = System.Linq.Enumerable.Concat<UnityEngine.Transform>(iEnumerable, iEnumerable2) //(IEnumerable`1 first, IEnumerable`1 second)

		if (local4 >= local30)
            goto INSN_184A47E8B
        endif
		local4 += local4

		if (local4 == local30)
            goto INSN_184A481C7
        endif
		local4 += 1

		INSN_184A47E8B:
		  = local4.

		if (local4 < local32)
		    local4 += local4
		    local4 += 1
		endif
        
		  = local4.

		if (local4 == 0)
            goto INSN_184A48215
        endif

		if (local4 >= local34)
            goto INSN_184A47F5B
        endif
		local4 += local4

		if (local4 == local34)
            goto INSN_184A481FB
        endif
		local4 += 1

		INSN_184A47F5B:
		  = local4.

		UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		System.Single single2 = localToWorldMatrix.m01
		System.Single single3 = localToWorldMatrix.m02
		System.Single single4 = localToWorldMatrix.m03

		UnityEngine.Transform transform = base.transform

		UnityEngine.Matrix4x4 localToWorldMatrix2 = .localToWorldMatrix
		System.Single single5 = localToWorldMatrix2.m01
		System.Single single6 = localToWorldMatrix2.m02
		System.Single single7 = localToWorldMatrix2.m03

		UnityEngine.Matrix4x4 inverse = .inverse
		System.Single single8 = inverse.m01
		System.Single single9 = inverse.m02
		System.Single single10 = inverse.m03

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single11 = matrix4x4.m01
		System.Single single12 = matrix4x4.m02
		System.Single single13 = matrix4x4.m03
		ulong local61 = 0

		UnityEngine.GameObject gameObject = local4.gameObject

		Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(gameObject) //(Object uobject)

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3

		System.Int32 int32 = .Add()
		endwhile
    
		goto INSN_184A48365
    
		 += constant107
		int32 += 312
		int32 += constant82
		 += constant107
		int32 += 312
		int32 += constant82

		INSN_184A481FB:
		 += constant107
		int32 += 312
		int32 += constant82

		INSN_184A48215:
		ulong local75 = 0

		if (local4 == 0)
        goto INSN_184A4829D
    endif

		if (local75 >= local76)
        goto INSN_184A48286
    endif
		local75 += local75
		local75 += 1

		INSN_184A48286:
		  = local75.

		INSN_184A4829D:

		if (local4 != 0)
        goto INSN_184A4836B
    endif
		local4 += local4
		local75 += 312
		local75 += constant112

		System.String name = .name

		System.String string = System.String.Concat("DissolveDuration cant be more than Duration in PhysicsRubbleAuthoring on ", name) //(String str0, String str1)

		UnityEngine.GameObject gameObject2 = .gameObject

		UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184A48365:
		throw new System.NullReferenceException()

		INSN_184A4836B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PhysicsRubbleAuthoring
	System.Void .ctor()
		this.Duration = 8
		this.DissolveDuration = 3

		base..ctor()
		return


