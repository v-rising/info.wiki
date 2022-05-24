Type: ReachCone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	UnityEngine.Vector3 get_o()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	UnityEngine.Vector3 get_a()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	UnityEngine.Vector3 get_b()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	UnityEngine.Vector3 get_c()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	System.Void .ctor(UnityEngine.Vector3 _o, UnityEngine.Vector3 _a, UnityEngine.Vector3 _b, UnityEngine.Vector3 _c)

		base..ctor()
		UnityEngine.Vector3[] local6 = new UnityEngine.Vector3[4]
		this.tetrahedron = local6
		UnityEngine.Vector3[] tetrahedron = this.tetrahedron
		System.Single single = _o.z
		tetrahedron[1] = single
		UnityEngine.Vector3[] tetrahedron2 = this.tetrahedron
		System.Single single2 = _a.z
		tetrahedron2[2] = single2
		UnityEngine.Vector3[] tetrahedron3 = this.tetrahedron
		System.Single single3 = _b.z
		tetrahedron3[4] = single3
		UnityEngine.Vector3[] tetrahedron4 = this.tetrahedron
		tetrahedron4[5] = constant15
		this.volume = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single4 = zero.z
		this.S.z = single4

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single5 = zero2.z
		this.B.z = single5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	System.Boolean get_isValid()
		System.Single volume = this.volume
		ulong local2 = 0
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
	System.Void Calculate()
		UnityEngine.Vector3[] tetrahedron = this.tetrahedron
		System.Int32 length = tetrahedron.Length
		UnityEngine.Vector3 local4 = tetrahedron[4]
		UnityEngine.Vector3 local6 = tetrahedron[2]

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		UnityEngine.Vector3[] tetrahedron2 = this.tetrahedron
		UnityEngine.Vector3 local9 = tetrahedron2[5]
		  =  * .
		System.Single local11 =  / 6
		this.volume = local11
		System.Int32 length2 = tetrahedron2.Length
		UnityEngine.Vector3 local13 = tetrahedron2[4]
		UnityEngine.Vector3 local15 = tetrahedron2[2]

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross(tetrahedron2, vector3) //(Vector3 lhs, Vector3 rhs)

		UnityEngine.Vector3 normalized = tetrahedron2.normalized
		UnityEngine.Vector3[] tetrahedron3 = this.tetrahedron
		System.Single single = normalized.z
		this.S.z = single
		System.Int32 length3 = tetrahedron3.Length
		UnityEngine.Vector3 local23 = tetrahedron3[5]
		UnityEngine.Vector3 local25 = tetrahedron3[4]

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross(tetrahedron3, vector3) //(Vector3 lhs, Vector3 rhs)

		UnityEngine.Vector3 normalized2 = tetrahedron3.normalized
		System.Single single2 = normalized2.z
		this.B.z = single2
		return
		throw new System.NullReferenceException()


