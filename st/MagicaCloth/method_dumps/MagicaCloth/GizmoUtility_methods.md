Type: GizmoUtility


	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawWireCapsule(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, UnityEngine.Vector3 scl, UnityEngine.Vector3 ldir, UnityEngine.Vector3 lup, System.Single length, System.Single startRadius, System.Single endRadius, System.Boolean resetMatrix)
		System.Single single = scl.z
		System.Single single2 = pos.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		ulong local13 = 0
		System.Single single3 = matrix4x4.m03

		UnityEngine.Gizmos.set_matrix()
		System.Single single4 = ldir.z
		ulong local18 = 0

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Gizmos.DrawWireSphere()
		ulong local21 = 0
		  = single4 * .
		  = single3 * .
		System.Single single5 = ldir.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(single4, local13) //(Single angle, Vector3 axis)

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single6 = vector32.z
		single3 = single4

		UnityEngine.Gizmos.DrawLine()
		local21 += 45
		System.Single single7 = ldir.z

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single8 = scl.z
		System.Single single9 = pos.z

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()
		local48 = single3

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Gizmos.DrawWireSphere()

		if ( != 0)

		    UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		    UnityEngine.Gizmos.set_matrix()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawWireSphere(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, UnityEngine.Vector3 scl, System.Single radius, System.Boolean drawSphere, System.Boolean drawAxis, System.Boolean resetMatrix)
		System.Single single = scl.z
		System.Single single2 = pos.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		local14 = radius
		System.Single single3 = zero.z

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single4 = zero2.z

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single5 = right.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Color green = UnityEngine.Color.green

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single6 = zero3.z

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single7 = up.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Color blue = UnityEngine.Color.blue

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero4 = UnityEngine.Vector3.zero
		System.Single single8 = zero4.z

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single9 = forward.z

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		UnityEngine.Gizmos.set_matrix()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawWireCube(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, UnityEngine.Vector3 size, System.Boolean resetMatrix)
		ulong local4 = 0

		UnityEngine.Vector3 one = UnityEngine.Vector3.one

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS(pos, local4, size) //(Vector3 pos, Quaternion q, Vector3 s)

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = size.z
		System.Single single2 = zero.z

		UnityEngine.Gizmos.DrawWireCube()

		if (resetMatrix != False)

		    UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		    UnityEngine.Gizmos.set_matrix()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawWireCone(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, System.Single length, System.Single radius, System.Int32 div)

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z
		ulong local8 = 0
		System.Single single2 = pos.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		System.Single single3 = matrix4x4.m02
		System.Single single4 = matrix4x4.m03

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single5 = forward.z

		if ( > 0)
		    ulong local18 = 0

		    UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		    System.Single single6 = forward2.z
		    System.Single local22 = single4 * 360

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(single3, local18) //(Single angle, Vector3 axis)

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    System.Single single7 = right.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    ulong local30 = 0

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single8 = zero.z

		    UnityEngine.Gizmos.DrawLine(zero, local30) //(Vector3 from, Vector3 to)

		    UnityEngine.Gizmos.DrawLine(zero, local30) //(Vector3 from, Vector3 to)

		    if (local8 > 0)

		        UnityEngine.Gizmos.DrawLine()
		    endif
            
		    local8 += 1
		endif
        

		UnityEngine.Vector3 right2 = UnityEngine.Vector3.right
		System.Single single9 = right2.z
		length = single3
		single4 = single3
		single9 = length

		UnityEngine.Gizmos.DrawLine()

		UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		UnityEngine.Gizmos.set_matrix()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawWireArrow(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, UnityEngine.Vector3 size, System.Boolean cross)
		System.Single single = size.z
		System.Single single2 = pos.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		System.Single single3 = matrix4x4.m02

		UnityEngine.Gizmos.set_matrix()
		UnityEngine.Vector3[] local12 = new UnityEngine.Vector3[5]
		local12[1] = local14
		local12[2] = local17
		local12[4] = local17
		local12[5] = local17
		local12[7] = local23

		if (cross != False)
		else
		endif
        
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 length = local12.Length
		System.Int32 local27 = length - 1

		if (local25 >= local27)
            goto INSN_181FA72D8
        endif
		System.Int32 0 = 0
		local25 += 1
		System.Int32 0 = 0

		UnityEngine.Gizmos.DrawLine()
		local25 += 1

		INSN_181FA72D8:
		ulong local31 = 0

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single4 = forward.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(single3, local31) //(Single angle, Vector3 axis)

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		System.Single single5 = size.z
		rot.x = constant31
		System.Single single6 = pos.z

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()
		local24 += 1

		UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		UnityEngine.Gizmos.set_matrix()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void DrawAxis(UnityEngine.Vector3 pos, UnityEngine.Quaternion rot, System.Single size, System.Boolean resetMatrix)

		UnityEngine.Vector3 one = UnityEngine.Vector3.one

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Gizmos.DrawRay()

		UnityEngine.Color green = UnityEngine.Color.green

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Gizmos.DrawRay()

		UnityEngine.Color blue = UnityEngine.Color.blue

		UnityEngine.Gizmos.set_color()

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z

		UnityEngine.Gizmos.DrawRay()

		if (resetMatrix != False)

		    UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity

		    UnityEngine.Gizmos.set_matrix()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GizmoUtility
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0
		ulong local1 = 0

		..ctor(1, 1, 1) //(Single r, Single g, Single b)
		ulong local2 = 0
		ulong local3 = 0
		MagicaCloth.GizmoUtility.ColorDynamic = local0

		..ctor(1, 1, local2) //(Single r, Single g, Single b)
		ulong local4 = 0
		MagicaCloth.GizmoUtility.ColorKinematic = local3

		..ctor(0.5, 0.5, 0.5) //(Single r, Single g, Single b)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		MagicaCloth.GizmoUtility.ColorInvalid = local4

		..ctor(local6, 1, local5) //(Single r, Single g, Single b)
		ulong local8 = 0
		ulong local9 = 0
		MagicaCloth.GizmoUtility.ColorCollider = local7

		..ctor(0.5, 0.30000001192092896, local8) //(Single r, Single g, Single b)
		ulong local10 = 0
		MagicaCloth.GizmoUtility.ColorNonSelectedCollider = local9

		..ctor(1, local10, 1) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorTriangle = local9
		ulong local13 = 0

		..ctor(local13, 1, 1) //(Single r, Single g, Single b)
		ulong local14 = 0
		MagicaCloth.GizmoUtility.ColorStructLine = local9

		..ctor(local14, 0.5, 1) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorBendLine = local9

		..ctor(0.550000011920929, 0.5, 0.699999988079071) //(Single r, Single g, Single b)
		ulong local17 = 0
		MagicaCloth.GizmoUtility.ColorNearLine = local9

		..ctor(1, 0.6499999761581421, local17) //(Single r, Single g, Single b)
		ulong local19 = 0
		MagicaCloth.GizmoUtility.ColorRotationLine = local9

		..ctor(1, 1, local19) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorAdjustLine = local9

		..ctor(0.550000011920929, 0.5, 0.699999988079071) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorAirLine = local9
		ulong local23 = 0
		ulong local24 = 0

		..ctor(1, local24, local23) //(Single r, Single g, Single b)
		ulong local25 = 0
		MagicaCloth.GizmoUtility.ColorBasePosition = local9

		..ctor(local25, 1, 1) //(Single r, Single g, Single b)
		ulong local27 = 0
		MagicaCloth.GizmoUtility.ColorDirectionMoveLimit = local9

		..ctor(1, 0.30000001192092896, local27) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorPenetration = local9

		..ctor(0.6000000238418579, 0.20000000298023224, 1) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorCollisionNormal = local9

		..ctor(1, 0.6000000238418579, 0.20000000298023224) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorVelocity = local9

		..ctor(1, 1, 1) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorDeformerPoint = local9
		ulong local33 = 0

		..ctor(0.5, 0.20000000298023224, local33) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorDeformerPointRange = local9

		..ctor(0.550000011920929, 0.5920000076293945, 0.7960000038146973) //(Single r, Single g, Single b)
		MagicaCloth.GizmoUtility.ColorWind = local9
		return


