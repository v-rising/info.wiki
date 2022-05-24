Type: HybridModelLocomotionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelLocomotionComponent
	System.Void Awake()
		UnityEngine.Animator animator = this.Animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(animator, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Animator animator2 = this.Animator

		    ProjectM.QuadrupedSecondaryAnimationHandler component = animator2.GetComponent<ProjectM.QuadrupedSecondaryAnimationHandler>()
		    this.QuadrupedSecondaryAnimationHandler = component
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelLocomotionComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)
		ulong local4 = 0
		UnityEngine.Animator animator = this.Animator
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local7) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name

		    System.String string = System.String.Concat("Animator is null in HybridModelLocomotionComponent on ", name) //(String str0, String str1)

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		    return
		endif
        

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 localScale = this.localScale
		UnityEngine.Animator animator2 = this.Animator

		UnityEngine.AnimatorControllerParameter[] parameters = animator2.parameters
		System.Int32 length = parameters.Length

		if (local4 >= length)
            goto INSN_184AC822C
        endif
		UnityEngine.AnimatorControllerParameter animatorControllerParameter = parameters[local4]

		System.String name2 = animatorControllerParameter.name
		ulong local30 = 0

		[instruction error - managed method being called is null]

		if (name2 != 0)
            goto INSN_184AC8224
        endif
		local4 += 1

		INSN_184AC8224:

		INSN_184AC822C:

		Unity.Entities.EntityManager entityManager = world.EntityManager

		System.Boolean boolean2 = world.AddComponentData<ProjectM.Hybrid.HybridModelLocomotionData>(hybridEntity, local30) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		world.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)

		if (this.StrafeSupport != False)

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager

		    System.Boolean boolean3 = world.AddComponentData<ProjectM.Hybrid.HybridModelStrafeLocomotionData>()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelLocomotionComponent
	System.Boolean HasContentErrors()
		UnityEngine.Animator animator = this.Animator
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat("Animator is null in HybridModelLocomotionComponent on ", name) //(String str0, String str1)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string, gameObject2) //(Object message, Object context)
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelLocomotionComponent
	System.Void Reset()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this.Animator = componentInChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelLocomotionComponent
	System.Void .ctor()
		this.UnitLocomotionSupport = True
		this.RunSpeedMultiplier = 1

		base..ctor()
		return


