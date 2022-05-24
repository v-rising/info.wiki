Type: Body


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia/Body
	System.Void Reset()
		UnityEngine.Transform transform = this.transform
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform transform2 = this.transform

		    UnityEngine.Vector3 position = .position
		    UnityEngine.Transform transform3 = this.transform
		    System.Single single = position.z
		    this.lazyPoint.z = single

		    UnityEngine.Vector3 position2 = .position
		    System.Single single2 = position2.z
		    this.lastPosition.z = single2

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single3 = zero.z
		    this.direction.z = single3
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia/Body
	System.Void Update(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight, System.Single deltaTime)
		UnityEngine.Transform transform = this.transform
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local6) //(Object x, Object y)

		if (boolean == False)

		    if (this.firstUpdate != boolean)
		        UnityEngine.Transform transform2 = this.transform
		        ulong local10 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, local10) //(Object x, Object y)

		        if (boolean2 == False)
		            UnityEngine.Transform transform3 = this.transform

		            UnityEngine.Vector3 position = transform2.position
		            UnityEngine.Transform transform4 = this.transform
		            System.Single single = position.z
		            this.lazyPoint.z = single

		            UnityEngine.Vector3 position2 = transform2.position
		            System.Single single2 = position2.z
		            this.lastPosition.z = single2

		            UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		            System.Single single3 = zero.z
		            this.direction.z = single3
		        endif
                
		        this.firstUpdate = False
		    endif
            
		    UnityEngine.Transform transform5 = this.transform

		    UnityEngine.Vector3 position3 = transform.position
		    System.Single single4 = this.lazyPoint.z
		    weight = deltaTime
		    System.Single local30 = weight * this.acceleration

		    System.Single single5 = UnityEngine.Mathf.Clamp01(local30) //(Single value)
		    ulong local32 = 0
		    this.direction.z = local32
		    System.Single single6 = this.lazyPoint.z
		    UnityEngine.Transform transform6 = this.transform
		    local33 = weight
		    this.lazyPoint.z = single6

		    UnityEngine.Vector3 position4 = single4.position
		    deltaTime = local33
		    local33 = local35
		    ulong local41 = 0
		    this.delta.z = local41
		    System.Single single7 = this.lazyPoint.z
		    local42 = local35
		    System.Single local44 = deltaTime * this.gravity
		    ulong local45 = 0
		    local42 = local33
		    this.lazyPoint.z = single7
		    this.lazyPoint.y = local44
		    RootMotion.FinalIK.Inertia/Body/EffectorLink[] effectorLinks = this.effectorLinks
		    System.Int32 length = effectorLinks.Length

		    if (local45 >= length)
                goto INSN_184515D8B
            endif
		    RootMotion.FinalIK.Inertia/Body/EffectorLink effectorLink = effectorLinks[local45]
		    RootMotion.FinalIK.FullBodyBipedEffector effector = effectorLink.effector

		    RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)
		    UnityEngine.Transform transform7 = this.transform
		    System.Single single8 = this.lazyPoint.z

		    UnityEngine.Vector3 position5 = single8.position
		    System.Single single9 = position5.z
		    local42 = deltaTime
		    local45 += 1
		    effector2.positionOffset.z = single9

		    INSN_184515D8B:
		    UnityEngine.Transform transform8 = this.transform

		    UnityEngine.Vector3 position6 = local45.position
		    System.Single single10 = position6.z
		    this.lastPosition.z = single10
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Inertia/Body
	System.Void .ctor()
		this.speed = 10
		this.acceleration = 3
		this.firstUpdate = True

		base..ctor()
		return


