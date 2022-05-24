Type: Point


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform transform2 = this.transform
		System.Single single = localPosition.z
		this.defaultLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotation = constant5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void FixTransform()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = this.defaultLocalPosition.z
		System.Single single2 = localPosition.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean != False)
		    UnityEngine.Transform transform2 = this.transform
		    System.Single single3 = this.defaultLocalPosition.z

		    transform2.set_localPosition()
		endif
        
		UnityEngine.Transform transform3 = this.transform

		UnityEngine.Quaternion localRotation = .localRotation
		UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		System.Boolean boolean2 = UnityEngine.Quaternion.op_Inequality()

		if (boolean2 == False)
            goto INSN_18510D9B4
        endif
		UnityEngine.Transform transform4 = this.transform
		UnityEngine.Quaternion defaultLocalRotation2 = this.defaultLocalRotation

		transform4.localRotation = defaultLocalRotation2

		INSN_18510D9B4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void UpdateSolverPosition()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.solverPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void UpdateSolverLocalPosition()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z
		this.solverPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void UpdateSolverState()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform transform2 = this.transform
		System.Single single = position.z
		this.solverPosition.z = single

		UnityEngine.Quaternion rotation = .rotation
		this.solverRotation = constant5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void UpdateSolverLocalState()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform transform2 = this.transform
		System.Single single = localPosition.z
		this.solverPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.solverRotation = constant5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver/Point
	System.Void .ctor()
		this.weight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.solverRotation = constant2

		base..ctor()
		return


