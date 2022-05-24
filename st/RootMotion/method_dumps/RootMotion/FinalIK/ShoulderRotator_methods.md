Type: ShoulderRotator


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	System.Void Start()

		RootMotion.FinalIK.FullBodyBipedIK component = base.GetComponent<RootMotion.FinalIK.FullBodyBipedIK>()
		this.ik = component
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver.OnPostUpdate
		RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		updateDelegate..ctor(this, {'RotateShoulders' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onPostUpdate, updateDelegate) //(Delegate a, Delegate b)
		ulong local9 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1838808E3
            endif
		endif
        
		solver.OnPostUpdate = local9
		throw new System.NullReferenceException()

		INSN_1838808E3:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	System.Void RotateShoulders()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    ulong local7 = 0

		    if (local7 < )

		        if (this.skip == False)
		            System.Single offset = this.offset
		            ulong local9 = 0
		            System.Single weight = this.weight
		            ulong local11 = 0

		            this.RotateShoulder(local11, weight, offset) //(FullBodyBipedChain chain, Single weight, Single offset)
		            System.Single offset2 = this.offset
		            System.Int32 1 = 1
		            System.Single weight2 = this.weight

		            this.RotateShoulder(1, weight2, offset2) //(FullBodyBipedChain chain, Single weight, Single offset)
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		            this.skip = True
		            RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK3.solver

		            solver2.Update()
		        endif
                
		        return
		    endif
            
		    this.skip = False
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	System.Void RotateShoulder(RootMotion.FinalIK.FullBodyBipedChain chain, System.Single weight, System.Single offset)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		System.Int32 local5 = chain.value__
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping = solver.GetLimbMapping(chain) //(FullBodyBipedChain chain)
		ulong local11 = 0

		RootMotion.FinalIK.IKMapping/BoneMap boneMap = limbMapping.GetBoneMap(local11) //(BoneMapType boneMap)

		UnityEngine.Vector3 swingDirection = limbMapping.swingDirection
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = fullBodyBipedIK2.solver

		RootMotion.FinalIK.IKEffector endEffector = solver2.GetEndEffector()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK3 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = fullBodyBipedIK3.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping2 = solver3.GetLimbMapping()
		ulong local26 = 0

		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = limbMapping2.GetBoneMap(local26) //(BoneMapType boneMap)
		UnityEngine.Transform transform = boneMap2.transform

		UnityEngine.Vector3 position = limbMapping2.position

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK4 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver4 = fullBodyBipedIK4.solver

		RootMotion.FinalIK.IKEffector endEffector2 = solver4.GetEndEffector()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK5 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver5 = fullBodyBipedIK5.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping3 = solver5.GetLimbMapping()
		UnityEngine.Transform bone1 = limbMapping3.bone1

		UnityEngine.Vector3 position2 = solver5.position
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK6 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver6 = fullBodyBipedIK6.solver

		RootMotion.FinalIK.FBIKChain chain = solver6.GetChain()
		RootMotion.FinalIK.IKSolver/Node[] nodes = chain.nodes
		RootMotion.FinalIK.IKSolver/Node local52 = nodes[0]
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK7 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver7 = fullBodyBipedIK7.solver

		RootMotion.FinalIK.FBIKChain chain2 = solver7.GetChain()
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = chain2.nodes
		RootMotion.FinalIK.IKSolver/Node local59 = nodes2[1]

		System.Single magnitude = local59.magnitude
		ulong local64 = 0

		System.Single single = UnityEngine.Mathf.Clamp(magnitude, local64, 1) //(Single value, Single min, Single max)
		local60 = single

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK8 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver8 = fullBodyBipedIK8.solver

		RootMotion.FinalIK.IKEffector endEffector3 = solver8.GetEndEffector()
		System.Single positionWeight = endEffector3.positionWeight
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK9 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver9 = fullBodyBipedIK9.solver
		System.Single local76 = positionWeight * solver9.IKPositionWeight

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK10 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver10 = fullBodyBipedIK10.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping4 = solver10.GetLimbMapping()
		UnityEngine.Transform parentBone = limbMapping4.parentBone
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK11 = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver11 = fullBodyBipedIK11.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping5 = solver11.GetLimbMapping()
		UnityEngine.Transform parentBone2 = limbMapping5.parentBone

		UnityEngine.Quaternion rotation = solver11.rotation

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		parentBone.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	RootMotion.FinalIK.IKMapping/BoneMap GetParentBoneMap(RootMotion.FinalIK.FullBodyBipedChain chain)
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		RootMotion.FinalIK.IKMappingLimb limbMapping = solver.GetLimbMapping(chain) //(FullBodyBipedChain chain)
		ulong local7 = 0

		RootMotion.FinalIK.IKMapping/BoneMap boneMap = limbMapping.GetBoneMap(local7) //(BoneMapType boneMap)
		return boneMap
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = solver.OnPostUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'RotateShoulders' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPostUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_183880200
                endif
		    endif
            
		    solver.OnPostUpdate = local12
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183880200:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.ShoulderRotator
	System.Void .ctor()
		this.weight = 1.5
		this.offset = 0.2

		base..ctor()
		return


