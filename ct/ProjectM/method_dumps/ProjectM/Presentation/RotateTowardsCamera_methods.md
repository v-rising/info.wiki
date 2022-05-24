Type: RotateTowardsCamera


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RotateTowardsCamera
	System.Void Update()
		ulong local2 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    UnityEngine.Camera _Camera = this._Camera
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(_Camera, local6) //(Object x, Object y)

		    if (boolean != False)
		        ulong local8 = 0

		        UnityEngine.Camera main = UnityEngine.Camera.main
		        this._Camera = main
		    endif
            
		    UnityEngine.Camera _Camera2 = this._Camera
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_Camera2, local12) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1825CABE7
            endif

		    UnityEngine.Transform transform = base.transform
		    UnityEngine.Camera _Camera3 = this._Camera

		    UnityEngine.Transform transform2 = _Camera3.transform
		    ProjectM.Presentation.RotateTowardsCamera/RotationModeEnum rotationMode = this.RotationMode

		    if (rotationMode == 0)
                goto INSN_1825CAAD8
            endif

		    if (rotationMode == 1)
                goto INSN_1825CAA5C
            endif

		    if (rotationMode == 2)
                goto INSN_1825CA9B1
            endif

		    UnityEngine.Vector3 forward = _Camera3.forward

		    _Camera3.Normalize()

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Euler()

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		    INSN_1825CA9B1:

		    UnityEngine.Vector3 forward2 = _Camera3.forward

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Euler()

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()

		    INSN_1825CAA5C:

		    UnityEngine.Vector3 position = _Camera3.position

		    UnityEngine.Vector3 position2 = _Camera3.position

		    INSN_1825CAAD8:

		    UnityEngine.Vector3 position3 = _Camera3.position

		    UnityEngine.Vector3 position4 = _Camera3.position

		    UnityEngine.Vector3 normalized = _Camera3.normalized

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.Euler()

		    UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.op_Multiply()

		    transform.set_rotation()

		    INSN_1825CABE7:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.RotateTowardsCamera
	System.Void .ctor()

		base..ctor()
		return


