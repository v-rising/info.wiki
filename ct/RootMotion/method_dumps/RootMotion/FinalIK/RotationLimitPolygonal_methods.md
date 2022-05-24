Type: RotationLimitPolygonal


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page14.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_rotation_limit_polygonal.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void SetLimitPoints(RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points)

		if (constant1 == 0)
		endif
        
		this.points = points

		this.BuildReachCones()
		return

		UnityEngine.Transform transform = base.transform
		ulong local6 = 0

		RootMotion.Warning.Log("The polygon must have at least 3 Limit Points.", transform, local6) //(String message, Transform context, Boolean logInEditMode)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	UnityEngine.Quaternion LimitRotation(UnityEngine.Quaternion rotation)
		  = rotation.

		if ( == 0)

		    rotation.Start()
		endif
        

		UnityEngine.Quaternion quaternion = .LimitSwing(rotation) //(Quaternion rotation)
		  = rotation.
		  = rotation.
		  = rotation.
		  = rotation.
		  = rotation.

		UnityEngine.Quaternion quaternion2 = RootMotion.FinalIK.RotationLimit.LimitTwist()
		this. = constant12
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void Start()
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points = this.points
		ulong local2 = 0

		if (points.Length < 3)

		    this.ResetToDefault()
		endif
        
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] reachCones = this.reachCones

		while (local2 < reachCones.Length)
		    RootMotion.FinalIK.RotationLimitPolygonal/ReachCone reachCone = reachCones[local2]

		    System.Boolean isValid = reachCone.isValid

		    if (isValid == False)

		        if (this.smoothIterations > local2)
		        else
		            RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] reachCones2 = this.reachCones
		            System.Int32 length = reachCones2.Length
		            local2 += 1
		            System.String[] local10 = new System.String[5]
		            local10[0] = "Reach Cone {point "

		            System.String string = .ToString()
		            local10[1] = string
		            local10[2] = ", point "

		            System.String string2 = .ToString()
		            local10[3] = string2
		            local10[4] = ", Origin} has negative volume. Make sure Axis vector is in the reachable area and the polygon is convex."

		            System.String string3 = System.String.Concat(local10) //(String[] values)
		        endif
                

		        UnityEngine.Transform transform = base.transform
		        ulong local20 = 0

		        RootMotion.Warning.Log(string3, transform, local20) //(String message, Transform context, Boolean logInEditMode)
		    endif
            
		    RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] reachCones3 = this.reachCones
		    local2 += 1
		endwhile
        

		UnityEngine.Vector3 normalized = .normalized
		System.Single single = normalized.z
		this.axis.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void ResetToDefault()
		System.Int64 local1 = 4
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] local2 = new RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[4]
		this.points = local2
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points = this.points
		ulong local4 = 0

		while (local4 < points.Length)
		    RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint limitPoint = new RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint()

		    limitPoint..ctor()

		    if (limitPoint != 0)

		        if (limitPoint == 0)
                    goto INSN_184FF45CD
                endif
		    endif
            
		    local4 += 4
		    limitPoint. = limitPoint
		    RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points2 = this.points
		    local4 += 1
		endwhile
        
		ulong local8 = 0

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.AngleAxis(local4, local8) //(Single angle, Vector3 axis)
		ulong local13 = 0

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(local4, local13) //(Single angle, Vector3 axis)
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points3 = this.points
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint local19 = points3[0]

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply(local4, local13) //(Quaternion lhs, Quaternion rhs)
		System.Single single = this.axis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		local19.point.z = single2
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points4 = this.points
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint local27 = points4[1]

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = this.axis.z

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector32.z
		local27.point.z = single4
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points5 = this.points
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint local37 = points5[2]

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()
		System.Single single5 = this.axis.z

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single6 = vector33.z
		local37.point.z = single6
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points6 = this.points
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint local49 = points6[3]

		UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion10 = UnityEngine.Quaternion.op_Multiply()
		System.Single single7 = this.axis.z

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single8 = vector34.z
		local49.point.z = single8

		this.BuildReachCones()
		return
		throw new System.NullReferenceException()

		INSN_184FF45CD:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void BuildReachCones()
		System.Int32 smoothIterations = this.smoothIterations
		ulong local3 = 0
		System.Int32 3 = 3

		System.Int32 int32 = UnityEngine.Mathf.Clamp(smoothIterations, local3, 3) //(Int32 value, Int32 min, Int32 max)
		this.smoothIterations = int32
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points = this.points
		System.Int32 length = points.Length
		UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[length]
		this.P = local7
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points2 = this.points
		ulong local9 = 0

		while (local9 < points2.Length)
		    UnityEngine.Vector3[] vector3Array = this.P
		    RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint limitPoint = points2[local9]

		    UnityEngine.Vector3 normalized = points2.normalized
		    System.Int32 0 = 0
		    local9 += 1
		    System.Single single = normalized.z
		    vector3Array[1] = single
		    RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points3 = this.points
		endwhile
        

		if (this.smoothIterations <= local9)
            goto INSN_184FF35D3
        endif

		UnityEngine.Vector3[] vector3Array2 = this.SmoothPoints()
		this.P = vector3Array2
		local9 += 1

		INSN_184FF35D3:
		UnityEngine.Vector3[] vector3Array3 = this.P
		System.Int32 length2 = vector3Array3.Length
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] local20 = new RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[length2]
		this.reachCones = local20
		System.Int32 length3 = local20.Length

		if (local9 >= length3)
            goto INSN_184FF3792
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 normalized2 = local9.normalized
		UnityEngine.Vector3[] vector3Array4 = this.P
		System.Int32 length4 = vector3Array4.Length
		System.Int32 0 = 0
		local9 += 1
		System.Int32 0 = 0
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone reachCone = new RootMotion.FinalIK.RotationLimitPolygonal/ReachCone()

		reachCone..ctor()

		if (reachCone == 0)
            goto INSN_184FF3755
        endif

		if (reachCone == 0)
            goto INSN_184FF398D
        endif

		INSN_184FF3755:
		local9 += 4
		reachCone. = reachCone
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] reachCones = this.reachCones
		local9 += 1

		if (reachCones != 0)
            goto INSN_184FF3620
        endif

		INSN_184FF3792:
		UnityEngine.Vector3[] vector3Array5 = this.P

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		UnityEngine.Vector3 normalized3 = local9.normalized
		UnityEngine.Vector3[] vector3Array6 = this.P
		System.Int32 length5 = vector3Array6.Length
		System.Int32 local41 = length5 - 1
		UnityEngine.Vector3 local42 = vector3Array6[1]
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone reachCone2 = new RootMotion.FinalIK.RotationLimitPolygonal/ReachCone()

		reachCone2..ctor()

		if (reachCone2 == 0)
            goto INSN_184FF38BD
        endif

		if (reachCone2 == 0)
            goto INSN_184FF39ED
        endif

		INSN_184FF38BD:
		System.Single volume = reachCone2.volume
		volume += 4
		reachCone2. = reachCone2

		if (local9 < )

		    volume.Calculate()
		    local9 += 1

		    if (local9 == 0)
		    endwhile
            
		    goto INSN_184FF392C
            
		else
		    return
		endif
        
		throw new System.NullReferenceException()

		INSN_184FF398D:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	UnityEngine.Vector3[] SmoothPoints()
		UnityEngine.Vector3[] vector3Array = this.P
		System.Int32 length = vector3Array.Length
		length += length
		UnityEngine.Vector3[] local3 = new UnityEngine.Vector3[length]
		UnityEngine.Vector3[] vector3Array2 = this.P
		System.Int32 length2 = vector3Array2.Length

		if (length2 > 3)

		    if (length2 != 4)

		        if (length2 != 5)

		            if (length2 != 6)

		                if (length2 != 7)
		                else
		                else
		                else
		                else
		                else
		                endif
                        
		                ulong local6 = 0
		                System.Int32 length3 = local3.Length

		                if (local6 >= length3)
                            goto INSN_184FF4947
                        endif
		                UnityEngine.Vector3[] vector3Array3 = this.P
		                local6 -= length
		                System.Int32 0 = 0
		                System.Single single = this.axis.z
		                  = local6 * .
		                System.Single single2 = this.axis.z
		                local6 += 2
		                System.Int32 0 = 0
		                local3[1] = single2

		                INSN_184FF4947:
		                System.Int64 local11 = 1

		                if (local11 >= local3.Length)
                            goto INSN_184FF4C4B
                        endif

		                UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		                System.Single single3 = zero.z

		                UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		                UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		                System.Single single4 = zero3.z

		                if (local11 <= 1)
                            goto INSN_184FF49FF
                        endif
		                System.Int32 length4 = local3.Length

		                if (local11 >= single4)
                            goto INSN_184FF49FC
                        endif
		                System.UInt32 local21 = local11 + 1

		                INSN_184FF49FC:

		                INSN_184FF49FF:

		                if (local11 == 1)
                            goto INSN_184FF4A4C
                        endif
		                System.Int32 length5 = local3.Length
		                System.Int32 local23 = length5 - 1

		                if (local11 != local23)
                            goto INSN_184FF4A91
                        endif
		                UnityEngine.Vector3 local24 = local3[1]

		                INSN_184FF4A4C:
		                System.Int32 length6 = local3.Length
		                UnityEngine.Vector3 local26 = local3[4]

		                INSN_184FF4A91:
		                System.Int32 local27 = length6 - 1
		                UnityEngine.Vector3 local28 = local3[1]
		                System.UInt32 local29 = local11 + 1
		                RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[] points = this.points
		                System.Int32 length7 = points.Length
		                System.UInt32 local32 = local11 - 1
		                single = single2
		                RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint limitPoint = points[local11]
		                System.Single local34 =  * limitPoint.tangentWeight
		                local11 += 2
		                local3[1] = local11

		                INSN_184FF4C4B:
		                System.Int32 length8 = local3.Length

		                if (local6 >= length8)
                            goto INSN_184FF4D92
                        endif
		                System.Single single5 = this.axis.z
		                System.Int32 0 = 0
		                System.Single single6 = this.axis.z
		                System.Single single7 = this.axis.z
		                  =  * .
		                local6 += 1
		                local3[1] = single7

		                INSN_184FF4D92:
		                return local3
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Single GetScalar(System.Int32 k)

		if (k > 3)

		    if (k != 4)

		        if (k != 5)

		            if (k != 6)

		                if (k != 7)
		                    return constant6
		                endif
                        
		                return constant7
		            endif
                    
		            return constant8
		        endif
                
		        return constant9
		    endif
            
		    return constant10
		endif
        
		return constant11



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	UnityEngine.Vector3 PointToTangentPlane(UnityEngine.Vector3 p, System.Single r)
		  = p.
		  =  * .
		  = p.
		this. = local3
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	UnityEngine.Vector3 TangentPointToSphere(UnityEngine.Vector3 q, System.Single r)
		  = q.
		  = q.
		System.Single local3 =  * 4
		  = q.
		this. = local4
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	UnityEngine.Quaternion LimitSwing(UnityEngine.Quaternion rotation)
		ulong local2 = 0

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		System.Boolean boolean = UnityEngine.Quaternion.op_Equality()

		if (boolean == False)
		      = rotation.

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    System.Int32 reachCone = rotation.GetReachCone(local2) //(Vector3 L)

		    if (reachCone != -1)
		          = rotation.
		          = reachCone.
		          =  * .
		        ulong local11 = 0

		        if ( > local11)
                    goto INSN_184FF3FC8
                endif
		          = rotation.

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		          = rotation.
		          = vector32.

		        UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()
		          = rotation.

		        UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply(rotation, vector32) //(Quaternion rotation, Vector3 point)

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    else

		        UnityEngine.Transform transform = rotation.transform
		        ulong local28 = 0

		        RootMotion.Warning.Log("RotationLimitPolygonal reach cones are invalid.", transform, local28) //(String message, Transform context, Boolean logInEditMode)
		    endif
            
		endif
        
		this. = constant24
		return this
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Int32 GetReachCone(UnityEngine.Vector3 L)
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] reachCones = this.reachCones
		System.Int32 length = reachCones.Length
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone local4 = reachCones[0]
		System.Single single = L.z
		System.Single single2 = local4.S.z
		ulong local7 = 0
		  = single * .
		ulong local8 = 0

		if (local7 < length)
		    System.Int32 local9 = length - 1
		    System.Single single3 = L.z
		    System.Single single4 = local4.S.z
		      = single3 * .
		    local7 += 1
		    RootMotion.FinalIK.RotationLimitPolygonal/ReachCone reachCone = reachCones[local7]
		    System.Single single5 = L.z
		    System.Single single6 = reachCone.S.z
		      = single5 * .

		    if (local8 <= )
		        local7 += 1
		    endif
            
		    return local7
		endif
        
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RotationLimitPolygonal
	System.Void .ctor()
		this.twistLimit = 180
		ulong local1 = 0
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[] local2 = new RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[local1]
		this.reachCones = local2

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z
		this.axis.z = single

		base..ctor()
		return


