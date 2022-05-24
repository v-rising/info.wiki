Type: Body


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Amplifier/Body
	System.Void Update(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single w, System.Single deltaTime)
		UnityEngine.Transform transform = this.transform
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local6) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform relativeTo = this.relativeTo
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(relativeTo, local10) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform transform2 = this.transform
		        UnityEngine.Transform relativeTo2 = this.relativeTo

		        UnityEngine.Vector3 position = relativeTo.position
		        UnityEngine.Transform relativeTo3 = this.relativeTo

		        UnityEngine.Vector3 position2 = relativeTo.position

		        UnityEngine.Vector3 vector3 = relativeTo.InverseTransformDirection()
		        System.Single single = vector3.z

		        if (this.firstUpdate != False)
		            System.Single single2 = vector3.z
		            this.lastRelativePos.z = single2
		            this.firstUpdate = False
		        endif
                
		        System.Single speed = this.speed
		        ulong local27 = 0
		        System.Single single3 = this.smoothDelta.z

		        System.Single single4 = UnityEngine.Mathf.Clamp01(speed) //(Single value)
		        w = single4
		        this.smoothDelta.z = single3
		        UnityEngine.Transform relativeTo4 = this.relativeTo

		        UnityEngine.Vector3 vector32 = relativeTo.TransformDirection()
		        UnityEngine.Transform root = solver.root

		        UnityEngine.Vector3 up = relativeTo.up
		        ulong local39 = 0

		        UnityEngine.Vector3 vector33 = RootMotion.V3Tools.ExtractVertical()
		        UnityEngine.Transform root2 = solver.root

		        UnityEngine.Vector3 up2 = relativeTo.up

		        UnityEngine.Vector3 vector34 = RootMotion.V3Tools.ExtractHorizontal()
		        single4 = speed
		        RootMotion.FinalIK.Amplifier/Body/EffectorLink[] effectorLinks = this.effectorLinks

		        while (local39 < effectorLinks.Length)
		            RootMotion.FinalIK.Amplifier/Body/EffectorLink effectorLink = effectorLinks[local39]
		            RootMotion.FinalIK.FullBodyBipedEffector effector = effectorLink.effector

		            RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)
		            RootMotion.FinalIK.Amplifier/Body/EffectorLink[] effectorLinks2 = this.effectorLinks
		            RootMotion.FinalIK.Amplifier/Body/EffectorLink effectorLink2 = effectorLinks2[local39]
		            System.Single single5 = effector2.positionOffset.z
		            single4 = speed
		            local39 += 1
		            single4 = local46
		            effector2.positionOffset.z = single5
		            RootMotion.FinalIK.Amplifier/Body/EffectorLink[] effectorLinks3 = this.effectorLinks
		        endwhile
                
		        this.lastRelativePos.z = single
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Amplifier/Body
	static UnityEngine.Vector3 Multiply(UnityEngine.Vector3 v1, UnityEngine.Vector3 v2)
		System.Single local2 =  * v2.x
		v2.x = local2
		System.Single local3 = local2 * v2.y
		v2.y = local3
		System.Single local4 =  * v2.z
		v2.z = local4
		System.Single single = v2.z
		v1.z = single
		return v1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Amplifier/Body
	System.Void .ctor()
		this.verticalWeight = 1
		this.horizontalWeight = 1
		this.speed = 3

		base..ctor()
		return


