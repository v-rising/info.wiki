Type: MathUtility


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single Clamp1(System.Single a)

		System.Boolean isNaN = System.Single.IsNaN(a) //(Single f)

		if (isNaN == False)

		    if (a > 1)
		    endif
            
		endif
        

		System.Boolean isNaN2 = System.Single.IsNaN(a) //(Single f)

		if (isNaN2 != False)
            goto INSN_1821F5875
        endif

		INSN_1821F5875:
		return a



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single Clamp01(System.Single a)

		System.Boolean isNaN = System.Single.IsNaN(a) //(Single f)

		if (isNaN == False)

		    if (a > 1)
		    endif
            
		endif
        

		System.Boolean isNaN2 = System.Single.IsNaN(a) //(Single f)
		ulong local5 = 0

		if (isNaN2 != False)
            goto INSN_18051C3A0
        endif

		if (local5 > a)
            goto INSN_18051C3A0
        endif

		INSN_18051C3A0:
		return a



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.float3 Project(Unity.Mathematics.float3 v, Unity.Mathematics.float3 n)
		System.Single single = n.z
		  =  * .
		v.z = single
		return v



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single Angle(Unity.Mathematics.float3 v1, Unity.Mathematics.float3 v2)
		System.Single single = v1.z
		  = single * .
		System.Single single2 = v2.z
		  = single2 * .
		System.Single single3 = v2.z
		System.Single single4 = v1.z
		  = single3 * .

		[instruction error - managed method being called is null]

		if (single4 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (single4 != 0)
            goto INSN_1821F57B2
        endif

		INSN_1821F57B2:
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.float3 ClampVector(Unity.Mathematics.float3 v, System.Single minlength, System.Single maxlength)
		  =  * .
		ulong local4 = 0

		if (local4 <= )

		    if (maxlength > local4)
		    else
		    endif
            
		endif
        
		v.z = Math
		return v



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.float3 ClampVector(Unity.Mathematics.float3 v, System.Single maxlength)
		  =  * .
		ulong local3 = 0

		if (local3 > )
		endif
        
		v.z = Math
		return v



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.float3 ClampDistance(Unity.Mathematics.float3 from, Unity.Mathematics.float3 to, System.Single maxlength)
		System.Single single = to.z
		ulong local5 = 0

		if ( < local5)
		    System.Single single2 = to.z
		    System.Single single3 = to.z
		else
		endif
        
		from.z = Math
		return from



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean ClampAngle(Unity.Mathematics.float3 dir, Unity.Mathematics.float3 basedir, System.Single maxAngle, Unity.Mathematics.float3& outdir)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single = float32.z
		  =  * .

		[instruction error - managed method being called is null]

		if (float32 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (float32 != 0)
            goto INSN_1821F59C0
        endif

		INSN_1821F59C0:
		ulong local15 = 0

		if (maxAngle >= local15)
            goto INSN_1821F5ABC
        endif

		INSN_1821F5ABC:
		System.Single single2 = dir.z
		outdir.z = single2
		ulong local17 = 0
		return local17

		if ( <= )
            goto INSN_1821F5B48
        endif

		if ( <= )
            goto INSN_1821F5B48
        endif

		INSN_1821F5B48:

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()
		  = quaternion.
		  =  * .
		  =  * .
		  =  * .
		  =  * .
		outdir.z = quaternion



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.quaternion FromToRotation(Unity.Mathematics.float3 from, Unity.Mathematics.float3 to, System.Single t)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		System.Single single = float32.z
		  =  * .

		[instruction error - managed method being called is null]

		if (float32 == 0)
		endif
        

		[instruction error - managed method being called is null]

		if (float32 != 0)
            goto INSN_1821F714F
        endif

		INSN_1821F714F:
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		from.x = identity

		if ( <= )
            goto INSN_1821F72A1
        endif

		if ( <= )
            goto INSN_1821F72A1
        endif

		INSN_1821F72A1:

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		System.Single local20 =  * 0.5
		ulong local22 = 0
		from.x = local22
		return from



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.quaternion FromToRotation(Unity.Mathematics.quaternion from, Unity.Mathematics.quaternion to)
		from.value = constant1
		return from



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single Angle(Unity.Mathematics.quaternion a, Unity.Mathematics.quaternion b)

		[instruction error - managed method being called is null]

		if ( == 0)
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1820776BB
        endif

		INSN_1820776BB:
		ulong local5 = 0
		return constant16
		return local5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.quaternion ClampAngle(Unity.Mathematics.quaternion from, Unity.Mathematics.quaternion to, System.Single maxAngle)

		[instruction error - managed method being called is null]

		if ( == 0)
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1821F5DAB
        endif

		INSN_1821F5DAB:
		ulong local5 = 0
		ulong local6 = 0

		if ( >= local6)
            goto INSN_1821F5E55
        endif

		INSN_1821F5E55:
		from.value = local5
		return from



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single ClosestPtPointSegmentRatio(Unity.Mathematics.float3 c, Unity.Mathematics.float3 a, Unity.Mathematics.float3 b)
		System.Single single = a.z
		System.Single single2 = b.z
		System.Single single3 = a.z
		System.Single single4 = c.z

		[instruction error - managed method being called is null]

		if (single4 == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local10 = 0

		if (single4 != 0)
            goto INSN_1821F61E9
        endif

		if (local10 > 1)
            goto INSN_1821F61E9
        endif

		INSN_1821F61E9:
		return 1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static Unity.Mathematics.float3 ClosestPtPointSegment(Unity.Mathematics.float3 c, Unity.Mathematics.float3 a, Unity.Mathematics.float3 b)
		System.Single single = b.z
		System.Single single2 = b.z
		System.Single single3 = a.z

		[instruction error - managed method being called is null]

		if (single3 == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local8 = 0

		if (single3 != 0)
            goto INSN_181BEEE5E
        endif

		if (local8 <= 0x3F800000)
            goto INSN_181BEEE61
        endif

		INSN_181BEEE5E:

		INSN_181BEEE61:
		System.Single single4 = b.z
		c.z = single
		return c



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectPointPlane(Unity.Mathematics.float3 planePos, Unity.Mathematics.float3 planeDir, Unity.Mathematics.float3 pos, Unity.Mathematics.float3& outpos)
		System.Single single = planePos.z
		System.Single single2 = pos.z
		System.Single single3 = planeDir.z
		  = single2 * .
		ulong local7 = 0

		if (local7 <= )
		    System.Single single4 = pos.z
		    outpos.z = single4
		    ulong local9 = 0
		    return local9
		endif
        
		  = single2 * .
		System.Single single5 = pos.z
		outpos.z = single5
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single IntersectPointPlaneDist(Unity.Mathematics.float3 planePos, Unity.Mathematics.float3 planeDir, Unity.Mathematics.float3 pos, Unity.Mathematics.float3& outPos)
		System.Single single = planePos.z
		System.Single single2 = pos.z
		System.Single single3 = planeDir.z
		  = single2 * .
		ulong local8 = 0
		System.Single single4 = planeDir.z
		System.Single single5 = pos.z
		  = single2 * .
		ulong local11 = 0

		if (local11 <= )
		else
		endif
        
		outPos.z = single5
		return local8



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectSegmentPlane(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 p, Unity.Mathematics.float3 pn, Unity.Mathematics.float3& opos)
		  =  * .
		  =  * .
		  =  * .
		ulong local11 = 0
		System.Single single = a.z
		a.z = single
		a.z = 1
		ulong local14 = 0
		return local14



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectPointSphere(Unity.Mathematics.float3 sc, System.Single sr, Unity.Mathematics.float3 pos, Unity.Mathematics.float3& outPos)
		ulong local6 = 0
		ulong local8 = 0

		if (sr > local8)

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		    System.Single single = pos.z
		    outPos.z = single
		else
		    System.Single single2 = pos.z
		    outPos.z = single2
		    ulong local14 = 0
		endif
        
		return local14



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectPointSphere(Unity.Mathematics.float3 p, Unity.Mathematics.float3 sc, System.Single sr)
		System.Single single = sc.z
		System.Single single2 = p.y
		System.Single single3 = p.z
		return single3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectRaySphere(Unity.Mathematics.float3 p, Unity.Mathematics.float3 d, Unity.Mathematics.float3 sc, System.Single sr, Unity.Mathematics.float3& q, System.Single& t)
		ulong local7 = 0
		. = 0
		System.Single single = sc.z
		System.Single single2 = p.z
		System.Single single3 = d.z
		  = single2 * .

		if ( > local7)

		    if ( <= local7)
		    endif
            

		    if (local7 <= )

		        if (local7 > )
		        endif
                
		        System.Single single4 = d.z
		        System.Single single5 = p.z
		    else
		        ulong local17 = 0
		    endif
            
		    return local17



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineSphare(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 sc, System.Single sr, Unity.Mathematics.float3& q)
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = sc.z
		System.Single single2 = a.z

		System.Boolean boolean = MagicaCloth.MathUtility.IntersectRaySphere()

		if (boolean != False)
		    ulong local24 = 0

		    if (local10 > local24)
		    else
		        ulong local25 = 0
		    endif
            
		    return local25



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectRayCone(Unity.Mathematics.float3 o, Unity.Mathematics.float3 d, Unity.Mathematics.float3 c, Unity.Mathematics.float3 v, System.Single cost, System.Single& t, Unity.Mathematics.float3& p)
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Single single = d.z
		  = local7 * .
		System.Single single2 = o.z
		  = local7 * .
		System.Single single3 = d.z
		System.Single local16 = local7 * 4

		if (local9 <= local7)

		    if (local9 != local7)
                goto INSN_1821F952B
            endif
		    System.Single single4 = o.z
		    System.Single single5 = v.z

		    if (local9 <= )

		        if (local9 <= constant2)
                    goto INSN_1821F9751
                endif
		    endif
            
		    ulong local20 = 0
		    return local20

		    INSN_1821F952B:
		    System.Single single6 = o.z
		    ulong local24 = 0
		    ulong local27 = 0

		    if (local8 != null)
                goto INSN_1821F9736
            endif

		    if (local8 != 0)
                goto INSN_1821F973C
            endif

		    if (local8 != 0)

		        INSN_1821F9736:

		        if (local7 <= local7)
                    goto INSN_1821F9719
                endif

		        INSN_1821F973C:

		        INSN_1821F9751:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineConeSurface(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 d, System.Single dlen, Unity.Mathematics.float3 c, Unity.Mathematics.float3 v, System.Single cost, Unity.Mathematics.float3 c1, Unity.Mathematics.float3 c2, Unity.Mathematics.float3& p)
		ulong local10 = 0
		. = 0
		ulong local11 = 0

		System.Boolean boolean = MagicaCloth.MathUtility.IntersectRayCone()

		if (boolean != False)

		    if (local10 <= dlen)
		        System.Single single = a.z
		          = single.

		        if (local11 <= dlen)

		            if (dlen <= 1)
		            else
		                ulong local17 = 0
		            endif
                    
		            return local17



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineCylinderSurface(Unity.Mathematics.float3 sa, Unity.Mathematics.float3 sb, Unity.Mathematics.float3 p, Unity.Mathematics.float3 q, System.Single r, System.Single& t)
		System.Single single = p.z
		ulong local8 = 0
		System.Single single2 = q.z
		System.Single single3 = p.z
		System.Single single4 = sa.z
		System.Single single5 = sb.z
		single2 = single5

		if (local8 > )

		    if (local8 > )
                goto INSN_1821F8186
            endif
		endif
        

		if ( <= )
            goto INSN_1821F7FB8
        endif

		if ( > )
            goto INSN_1821F8186
        endif

		INSN_1821F7FB8:
		single2 = single5
		single2 = single5

		if (local8 > single2)
            goto INSN_1821F8186
        endif

		if (local8 > single5)
            goto INSN_1821F8186
        endif

		if (single5 > 1)
            goto INSN_1821F8186
        endif

		if (local8 > single5)
            goto INSN_1821F8150
        endif

		if (single5 > )
            goto INSN_1821F8101
        endif

		INSN_1821F8101:

		if ( >= local8)
            goto INSN_1821F8186
        endif

		INSN_1821F8150:

		if (local8 >= )
            goto INSN_1821F8186
        endif

		INSN_1821F8186:
		ulong local15 = 0
		return local15



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineCylinderSurface(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 c1, Unity.Mathematics.float3 c2, System.Single r1, System.Single r2, Unity.Mathematics.float3& p)
		ulong local8 = 0
		System.Single single = c2.z
		System.Single single2 = c1.z
		System.Single single3 = b.z

		System.Boolean boolean = MagicaCloth.MathUtility.IntersectLineCylinderSurface()

		if (boolean == False)
		else
		    System.Single single4 = a.z
		    System.Single single5 = b.y
		    System.Single single6 = a.z
		    System.Single single7 = a.z
		    ulong local22 = 0
		    ulong local23 = 0
		    System.Single single8 = c1.z

		    if ( <= )
		        System.Single single9 = c2.z
		        ulong local32 = 0
		    else
		        System.Single single10 = c1.z
		        ulong local36 = 0
		    endif
            
		    ulong local38 = 0
		    System.Single single11 = a.z

		    System.Boolean boolean2 = MagicaCloth.MathUtility.IntersectRayCone()

		    if (boolean2 == False)
                goto INSN_1821F88ED
            endif

		    if (local38 > local23)
                goto INSN_1821F88ED
            endif
		    System.Single single12 = c1.z
		    System.Single single13 = c1.z

		    if (local8 > local22)
                goto INSN_1821F88ED
            endif

		    INSN_1821F88ED:
		    ulong local48 = 0
		endif
        
		return local48



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineCapsule(Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 c1, Unity.Mathematics.float3 c2, System.Single r1, System.Single r2, Unity.Mathematics.float3& p)
		System.Single single = a.z

		[instruction error - managed method being called is null]

		if (single == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local14 = 0

		if (single != 0)
            goto INSN_1821F78F7
        endif

		if (local14 <= 0x3F800000)
            goto INSN_1821F78FA
        endif

		INSN_1821F78F7:

		INSN_1821F78FA:
		ulong local21 = 0

		if ( >= local21)
            goto INSN_1821F7C3C
        endif

		System.Boolean boolean = MagicaCloth.MathUtility.IntersectLineSphare()

		if (boolean == False)
            goto INSN_1821F7B18
        endif

		if (local14 >= local21)
            goto INSN_1821F7C3C
        endif

		INSN_1821F7B18:

		System.Boolean boolean2 = MagicaCloth.MathUtility.IntersectLineSphare()

		if (boolean2 == False)
            goto INSN_1821F7BCA
        endif

		if (local21 >= local14)
            goto INSN_1821F7C3C
        endif

		INSN_1821F7BCA:

		System.Boolean boolean3 = MagicaCloth.MathUtility.IntersectLineCylinderSurface()

		INSN_1821F7C3C:
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectTrianglePointDistance(Unity.Mathematics.float3 p, Unity.Mathematics.float3 p0, Unity.Mathematics.float3 p1, Unity.Mathematics.float3 p2, System.Single restDist, System.Single compressionStiffness, System.Single stretchStiffness, Unity.Mathematics.float3& corr, Unity.Mathematics.float3& corr0, Unity.Mathematics.float3& corr1, Unity.Mathematics.float3& corr2)
		ulong local12 = 0
		ulong local17 = 0
		System.Single single = p0.z
		System.Single single2 = p1.z
		System.Single single3 = p0.z
		System.Single single4 = p2.z
		System.Single single5 = p0.z
		System.Single single6 = p.z
		single2 = single4

		if (local12 <= local17)

		    if (local12 > local17)
		        System.Single single7 = p0.z
		        System.Single single8 = p1.z
		        single2 = single8

		        if (local12 == local17)
		        else
		            System.Single single9 = p0.z
		            System.Single single10 = p.z
		        endif
                
		    else
		        System.Single single11 = p2.z
		        System.Single single12 = p0.z
		        single2 = single12

		        if (local12 == local17)
		        else
		            System.Single single13 = p2.z
		            System.Single single14 = p.z
		        endif
                
		        System.Single single15 = p1.z
		        System.Single single16 = p2.z
		        single2 = single16

		        if (local12 != local17)
                    goto INSN_1821FB441
                endif

		        INSN_1821FB441:
		        System.Single single17 = p1.z
		        System.Single single18 = p.z
		    endif
            
		    System.Single single19 = p0.z
		    System.Single single20 = p1.z
		    System.Single single21 = p2.z
		    System.Single single22 = p.z
		    ulong local48 = 0
		    single21 = single19
		    ulong local50 = 0

		    if (local50 > single16)
                goto INSN_1821FB81C
            endif

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		    System.Single single23 = float3.z
		    single21 = single23

		    if (local50 == single16)
                goto INSN_1821FB81C
            endif

		    if (local12 > local50)
                goto INSN_1821FB743
            endif

		    INSN_1821FB743:

		    if (local12 == local50)
                goto INSN_1821FB81C
            endif
		    single23 = single21
		      = local50 * .
		      = local50 * .
		      = local50 * .
		      = local50 * .
		      = local50 * .

		    INSN_1821FB81C:
		    ulong local54 = 0
		    return local54



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectTrianglePointDistanceSide(Unity.Mathematics.float3 p, Unity.Mathematics.float3 p0, Unity.Mathematics.float3 p1, Unity.Mathematics.float3 p2, System.Single restDist, System.Single compressionStiffness, System.Single stretchStiffness, System.Single side, Unity.Mathematics.float3& corr, Unity.Mathematics.float3& corr0, Unity.Mathematics.float3& corr1, Unity.Mathematics.float3& corr2)
		ulong local13 = 0
		ulong local18 = 0
		System.Single single = p0.z
		System.Single single2 = p1.z
		System.Single single3 = p0.z
		System.Single single4 = p2.z
		System.Single single5 = p0.z
		System.Single single6 = p.z
		  = single2 * .
		single2 = single4

		if (local13 <= local18)

		    if (local13 > single4)
		        single2 = single4
		        System.Single single7 = p0.z
		        System.Single single8 = p1.z

		        if (local13 == single4)
		        else
		            single4 = single6
		            System.Single single9 = p0.z
		            single4 = single8
		            System.Single single10 = p.z
		        endif
                
		    else
		        single2 = single4
		        System.Single single11 = p2.z
		        System.Single single12 = p0.z

		        if (local13 == single4)
		        else
		            single4 = single6
		            System.Single single13 = p2.z
		            single4 = single12
		            System.Single single14 = p.z
		        endif
                
		        ulong local37 = 0
		        System.Single single15 = p1.z
		        System.Single single16 = p2.z
		        single12 = single16

		        if (local13 != single4)
                    goto INSN_1821FAA03
                endif

		        INSN_1821FAA03:
		        System.Single single17 = p1.z
		        System.Single single18 = p.z
		    endif
            
		    System.Single single19 = p0.z
		    single12 = single6
		    System.Single single20 = p1.z
		    System.Single single21 = p2.z
		    System.Single single22 = p.z
		    single12 = single6
		    ulong local50 = 0
		    single6 = single19
		    single21 = single22
		    ulong local51 = 0
		    ulong local52 = 0

		    if (local52 > local37)
                goto INSN_1821FAE86
            endif
		      = local51 * .
		    single21 = single6
		      = single21 * .
		      = single20 * .
		      = single6 * .
		      =  * .
		      = local51 * .

		    if (local13 <= single21)
                goto INSN_1821FAC8D
            endif

		    INSN_1821FAC8D:

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		    System.Single single23 = float3.z
		    single22 = single19
		    single6 = single19
		    single21 = single19
		    single21 = single23

		    if (local13 == single21)
                goto INSN_1821FAE86
            endif

		    if (local13 > single23)
                goto INSN_1821FADA7
            endif

		    INSN_1821FADA7:

		    if (local13 == single23)
                goto INSN_1821FAE86
            endif
		    single23 = single21
		    single20 = single23
		      = single23 * .
		    single21 = single23
		    single20 = single23
		    single21 = single23
		      = single21 * .
		    single23 = single22
		      = single23 * .
		      = single23 * .
		    single21 = single23
		      = single23 * .

		    INSN_1821FAE86:
		    ulong local56 = 0
		    return local56



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectTrianglePointDistanceSide2(Unity.Mathematics.float3 p, Unity.Mathematics.float3 p0, Unity.Mathematics.float3 p1, Unity.Mathematics.float3 p2, System.Single radius, System.Single restDist, System.Single compressionStiffness, System.Single stretchStiffness, System.Single side, Unity.Mathematics.float3& corr, Unity.Mathematics.float3& corr0, Unity.Mathematics.float3& corr1, Unity.Mathematics.float3& corr2)
		ulong local14 = 0
		ulong local19 = 0
		System.Single single = p0.z
		System.Single single2 = p1.z
		System.Single single3 = p0.z
		System.Single single4 = p2.z
		System.Single single5 = p0.z
		System.Single single6 = p.z
		single2 = single4

		if (local14 <= local19)

		    if (local14 > local19)
		        System.Single single7 = p0.z
		        System.Single single8 = p1.z
		        single2 = single8

		        if (local14 == local19)
		        else
		            System.Single single9 = p0.z
		            System.Single single10 = p.z
		        endif
                
		    else
		        System.Single single11 = p2.z
		        System.Single single12 = p0.z
		        single2 = single12

		        if (local14 == local19)
		        else
		            System.Single single13 = p2.z
		            System.Single single14 = p.z
		        endif
                
		        ulong local38 = 0
		        System.Single single15 = p1.z
		        System.Single single16 = p2.z
		        single2 = single16

		        if (local14 != local19)
                    goto INSN_1821FA091
                endif

		        INSN_1821FA091:
		        System.Single single17 = p1.z
		        System.Single single18 = p.z
		    endif
            
		    System.Single single19 = p0.z
		    System.Single single20 = p1.z
		    System.Single single21 = p2.z
		    System.Single single22 = p.z
		    ulong local50 = 0
		    single21 = single19
		    ulong local52 = 0

		    if (local52 > single21)
                goto INSN_1821FA46A
            endif

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		    System.Single single23 = float3.z

		    if (local52 == single21)
                goto INSN_1821FA46A
            endif

		    if (local14 > local52)
                goto INSN_1821FA390
            endif

		    INSN_1821FA390:

		    if (local14 == local52)
                goto INSN_1821FA46A
            endif
		      = local38 * .
		      = local38 * .
		      = local38 * .
		      = local38 * .
		      = local38 * .

		    INSN_1821FA46A:
		    ulong local56 = 0
		    return local56



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single DistanceTrianglePoint(Unity.Mathematics.float3 p, Unity.Mathematics.float3 p0, Unity.Mathematics.float3 p1, Unity.Mathematics.float3 p2)
		ulong local10 = 0
		ulong local36 = 0
		return local36



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single DistanceTriangleCenter(Unity.Mathematics.float3 p, Unity.Mathematics.float3 p0, Unity.Mathematics.float3 p1, Unity.Mathematics.float3 p2)
		System.Single single = p1.z
		System.Single single2 = p0.z
		System.Single single3 = p2.z
		System.Single single4 = p.z
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single DirectionPointTriangle(Unity.Mathematics.float3 p, Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 c)
		System.Single single = a.z
		System.Single single2 = b.z
		System.Single single3 = a.z
		System.Single single4 = c.z
		System.Single single5 = a.z
		System.Single single6 = p.z
		ulong local11 = 0

		if ( > local11)
		else
		    ulong local12 = 0
		endif
        

		if (local11 > )
            goto INSN_1821F68C8
        endif

		INSN_1821F68C8:
		return local12



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Boolean IntersectLineTriangle(Unity.Mathematics.float3 p, Unity.Mathematics.float3 q, Unity.Mathematics.float3 a, Unity.Mathematics.float3 b, Unity.Mathematics.float3 c, Unity.Mathematics.float3& hitpos, System.Single& t, Unity.Mathematics.float3& n)
		ulong local9 = 0
		System.Single single = a.z
		System.Single single2 = b.z
		System.Single single3 = a.z
		System.Single single4 = q.z
		System.Single single5 = p.z
		p.z = single5

		if (local9 < )
		    System.Single single6 = a.z
		    System.Single single7 = p.z
		    b.x = 

		    if (local9 <= )

		        if ( <= )
		              = single7 * .
		              = single5 * .

		            if (local9 <= single5)

		                if (single5 <= )

		                    if (local9 <= single5)

		                        if (single5 <= )
		                            System.Single single8 = a.z
		                            System.Single single9 = b.z
		                            b.x = 
		                            single8 = single3
		                        else
		                            ulong local21 = 0
		                        endif
                                
		                        return local21



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single ClosestPtSegmentSegment(Unity.Mathematics.float3 p1, Unity.Mathematics.float3 q1, Unity.Mathematics.float3 p2, Unity.Mathematics.float3 q2, System.Single& s, System.Single& t, Unity.Mathematics.float3& c1, Unity.Mathematics.float3& c2)
		System.Single single = p1.z
		System.Single single2 = q1.z
		ulong local11 = 0
		System.Single single3 = p2.z
		System.Single single4 = q2.z
		System.Single single5 = p2.z
		System.Single single6 = p1.z
		single2 = single4
		single2 = single4

		[instruction error - managed method being called is null]

		if (single6 == 0)
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local18 = 0

		if (single6 != 0)
            goto INSN_1821F6431
        endif

		if (local18 <= 0x3F800000)
            goto INSN_1821F6435
        endif

		INSN_1821F6431:

		INSN_1821F6435:
		local17. = single6
		System.Single single7 = p2.z
		p1.z = single7
		  = local17.
		System.Single single8 = p2.z
		  = local17.
		ulong local22 = 0
		ulong local23 = 0

		[instruction error - managed method being called is null]

		if (local22 > local23)
            goto INSN_1821F65AF
        endif

		[instruction error - managed method being called is null]

		INSN_1821F65AF:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (single8 != 0)
            goto INSN_1821F65F5
        endif

		if (single8 <= 0x3F800000)
            goto INSN_1821F65F8
        endif

		INSN_1821F65F5:

		INSN_1821F65F8:
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local29 = 0

		if (single8 != 0)
            goto INSN_1821F660E
        endif

		if (local29 <= 0x3F800000)
            goto INSN_1821F6611
        endif

		INSN_1821F660E:

		INSN_1821F6611:
		System.Single single9 = p1.z
		local28. = single7
		System.Single single10 = p2.z
		p1.z = single10
		  = local28.
		return single7



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single GetBezierValue(MagicaCloth.BezierParam bparam, System.Single t)

		System.Single endValue = bparam.EndValue

		System.Single curveValue = bparam.CurveValue

		if (bparam == 0)
		else
		    System.Single local8 = curveValue * 0.5
		    endValue = local8
		endif
        
		return endValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MathUtility
	static System.Single GetBezierValue(System.Single sval, System.Single eval, System.Single curve, System.Single t)
		sval = eval
		return sval
		System.Single local5 =  * 0.5
		return local5


