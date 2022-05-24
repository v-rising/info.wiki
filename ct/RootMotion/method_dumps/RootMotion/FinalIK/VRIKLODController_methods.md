Type: VRIKLODController


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKLODController
	System.Void Start()

		RootMotion.FinalIK.VRIK component = base.GetComponent<RootMotion.FinalIK.VRIK>()
		this.ik = component



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKLODController
	System.Void Update()
		RootMotion.FinalIK.VRIK vRIK = this.ik
		RootMotion.FinalIK.IKSolverVR solver = vRIK.solver
		ulong local3 = 0

		if (this.allowCulled != local3)
		    UnityEngine.Renderer lODRenderer = this.LODRenderer
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(lODRenderer, local6) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.Renderer lODRenderer2 = this.LODRenderer

		        System.Boolean isVisible = lODRenderer2.isVisible

		        if (isVisible != False)
                    goto INSN_1851122CF
                endif
		    else
		    else
		        RootMotion.FinalIK.VRIK vRIK2 = this.ik

		        UnityEngine.Transform transform = vRIK2.transform

		        UnityEngine.Vector3 position = .position
		        ulong local17 = 0
		        System.Single single = position.z

		        UnityEngine.Camera main = UnityEngine.Camera.main

		        UnityEngine.Transform transform2 = main.transform

		        UnityEngine.Vector3 position2 = .position
		        System.Single single2 = position2.z

		        System.Single sqrMagnitude = .sqrMagnitude
		        System.Single lODDistance = this.LODDistance
		        ulong local28 = 0
		    endif
            
		    solver.LOD = local28
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKLODController
	System.Int32 GetLODLevel()
		ulong local1 = 0

		if (this.allowCulled != local1)
		    UnityEngine.Renderer lODRenderer = this.LODRenderer
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(lODRenderer, local4) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.Renderer lODRenderer2 = this.LODRenderer

		        System.Boolean isVisible = lODRenderer2.isVisible

		        if (isVisible != False)
                    goto INSN_1851120EC
                endif
		        return 2
		    endif
            
		    ulong local9 = 0
		    return local9
		endif
        
		RootMotion.FinalIK.VRIK vRIK = this.ik

		UnityEngine.Transform transform = vRIK.transform

		UnityEngine.Vector3 position = .position
		ulong local15 = 0
		System.Single single = position.z

		UnityEngine.Camera main = UnityEngine.Camera.main

		UnityEngine.Transform transform2 = main.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		System.Single sqrMagnitude = .sqrMagnitude
		System.Single lODDistance = this.LODDistance
		ulong local26 = 0
		return local26
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIKLODController
	System.Void .ctor()
		this.LODDistance = 15
		this.allowCulled = True

		base..ctor()
		return


