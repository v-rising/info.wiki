Type: FullBodyBipedIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page8.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_full_body_biped_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void OpenSetupTutorial()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=7__IafZGwvI") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void OpenInspectorTutorial()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=tgRMsTphjJo") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void SetReferences(RootMotion.BipedReferences references, UnityEngine.Transform rootNode)
		this.references = references
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver
		RootMotion.BipedReferences references = this.references

		solver.SetToReferences(references, rootNode) //(BipedReferences references, Transform rootNode)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	RootMotion.FinalIK.IKSolver GetIKSolver()
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver
		return solver



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Boolean ReferencesError(System.String& errorMessage)
		RootMotion.BipedReferences references = this.references

		System.Boolean boolean = RootMotion.BipedReferences.SetupError(references, errorMessage) //(BipedReferences references, String& errorMessage)

		if (boolean == False)
		    RootMotion.BipedReferences references2 = this.references
		    UnityEngine.Transform[] spine = references2.spine

		    if (spine.Length != 0)
		        RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver
		        UnityEngine.Transform rootNode = solver.rootNode
		        ulong local10 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(rootNode, local10) //(Object x, Object y)

		        if (boolean2 == False)
		            RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = this.solver
		            UnityEngine.Transform rootNode2 = solver2.rootNode
		            RootMotion.BipedReferences references3 = this.references
		            UnityEngine.Transform pelvis = references3.pelvis

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(rootNode2, pelvis) //(Object x, Object y)

		            if (boolean3 != False)
		                RootMotion.BipedReferences references4 = this.references
		                ulong local19 = 0
		                UnityEngine.Transform[] spine2 = references4.spine

		                if (local19 < spine2.Length)
		                    RootMotion.FinalIK.IKSolverFullBodyBiped solver3 = this.solver
		                    UnityEngine.Transform rootNode3 = solver3.rootNode
		                    UnityEngine.Transform[] spine3 = references4.spine
		                    UnityEngine.Transform transform = spine3[local19]

		                    System.Boolean boolean4 = UnityEngine.Object.op_Equality(rootNode3, transform) //(Object x, Object y)

		                    if (boolean4 != False)
                                goto INSN_1850CFFA4
                            endif
		                    RootMotion.BipedReferences references5 = this.references
		                    local19 += 1
		                endif
                        
		                errorMessage. = "The Root Node has to be one of the bones in the Spine or the Pelvis, can not initiate the solver."
		                return True
		            endif
                    
		        endif
                
		        errorMessage. = "Root Node bone is null, can not initiate the solver."
		    endif
            
		    errorMessage. = "References has no spine bones assigned, can not initiate the solver."
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Boolean ReferencesWarning(System.String& warningMessage)
		RootMotion.BipedReferences references = this.references

		System.Boolean boolean = RootMotion.BipedReferences.SetupWarning(references, warningMessage) //(BipedReferences references, String& warningMessage)

		if (boolean == False)
		    RootMotion.BipedReferences references2 = this.references
		    UnityEngine.Transform rightUpperArm = references2.rightUpperArm

		    UnityEngine.Vector3 position = references.position
		    RootMotion.BipedReferences references3 = this.references
		    UnityEngine.Transform leftUpperArm = references3.leftUpperArm

		    UnityEngine.Vector3 position2 = references.position
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver
		    UnityEngine.Transform rootNode = solver.rootNode

		    UnityEngine.Vector3 position3 = references.position
		    RootMotion.BipedReferences references4 = this.references
		    UnityEngine.Transform leftUpperArm2 = references4.leftUpperArm

		    UnityEngine.Vector3 position4 = references.position

		    UnityEngine.Vector3 normalized = references.normalized

		    UnityEngine.Vector3 normalized2 = references.normalized
		      =  * .
		    RootMotion.BipedReferences references5 = this.references
		    UnityEngine.Transform rightThigh = references5.rightThigh

		    UnityEngine.Vector3 position5 = references.position
		    RootMotion.BipedReferences references6 = this.references
		    UnityEngine.Transform leftThigh = references6.leftThigh

		    UnityEngine.Vector3 position6 = references.position
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = this.solver
		    UnityEngine.Transform rootNode2 = solver2.rootNode

		    UnityEngine.Vector3 position7 = references.position
		    RootMotion.BipedReferences references7 = this.references
		    UnityEngine.Transform leftThigh2 = references7.leftThigh

		    UnityEngine.Vector3 position8 = references.position

		    UnityEngine.Vector3 normalized3 = references.normalized

		    UnityEngine.Vector3 normalized4 = references.normalized
		      =  * .
		    warningMessage. = "The root node, the left thigh and the right thigh bones should ideally form a triangle that is as close to equilateral as possible. Currently the root node bone seems to be very close to the line between the left thigh and the right thigh bones. This might cause unwanted behaviour like the hip turning upside down when pulled by an effector.Please set the root node bone to be one of the higher bones in the spine."
		    return True
		    warningMessage. = "The root node, the left upper arm and the right upper arm bones should ideally form a triangle that is as close to equilateral as possible. Currently the root node bone seems to be very close to the line between the left upper arm and the right upper arm bones. This might cause unwanted behaviour like the spine turning upside down when pulled by a hand effector.Please set the root node bone to be one of the lower bones in the spine."
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void Reinitiate()
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver
		UnityEngine.Transform rootNode = solver.rootNode
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = this.solver
		RootMotion.BipedReferences references = this.references

		solver2.SetToReferences(references, rootNode) //(BipedReferences references, Transform rootNode)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void AutoDetectReferences()
		RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		bipedReferences..ctor()
		this.references = bipedReferences

		UnityEngine.Transform transform = base.transform
		ulong local5 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = RootMotion.BipedReferences.AutoDetectReferences()
		RootMotion.BipedReferences references = this.references
		RootMotion.FinalIK.IKSolverFullBodyBiped solver = this.solver

		UnityEngine.Transform transform2 = RootMotion.FinalIK.IKSolverFullBodyBiped.DetectRootNodeBone(references) //(BipedReferences references)
		solver.rootNode = transform2
		RootMotion.FinalIK.IKSolverFullBodyBiped solver2 = this.solver
		UnityEngine.Transform rootNode = solver2.rootNode
		RootMotion.BipedReferences references2 = this.references

		solver2.SetToReferences(references2, rootNode) //(BipedReferences references, Transform rootNode)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FullBodyBipedIK
	System.Void .ctor()
		RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		bipedReferences..ctor()
		this.references = bipedReferences
		RootMotion.FinalIK.IKSolverFullBodyBiped iKSolverFullBodyBiped = new RootMotion.FinalIK.IKSolverFullBodyBiped()

		iKSolverFullBodyBiped..ctor()
		this.solver = iKSolverFullBodyBiped

		base..ctor()
		return


