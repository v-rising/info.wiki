Type: BakerUtilities


	Generated Pseudocode:

	Declaring Type: RootMotion.BakerUtilities
	static System.Void ReduceKeyframes(UnityEngine.AnimationCurve curve, System.Single maxError)
		ulong local2 = 0

		if (local2 < maxError)

		    UnityEngine.Keyframe[] reducedKeyframes = RootMotion.BakerUtilities.GetReducedKeyframes(curve, maxError) //(AnimationCurve curve, Single maxError)

		    curve.keys = reducedKeyframes
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerUtilities
	static UnityEngine.Keyframe[] GetReducedKeyframes(UnityEngine.AnimationCurve curve, System.Single maxError)

		UnityEngine.Keyframe[] keys = curve.keys
		System.Int64 local4 = 1
		ulong local5 = 0
		System.Int32 length = keys.Length
		System.Int32 local7 = length - 1

		if (local4 < local7)

		    if (length > 2)
		        UnityEngine.Keyframe[] local8 = new UnityEngine.Keyframe[length]
		        System.Int32 length2 = keys.Length

		        if (local5 < length2)

		            if (local4 != local5)
		                System.Int64 local11 = local5 * 28
		                local11 += 32
		                local11 += keys

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]
		                ulong local15 = 0

		                ..ctor()
		                System.Int64 local16 = local5 * 28
		                local5 += 1
		                local16. = local15
		                local16. = local15
		            endif
                    
		            local5 += 1
		        endif
                
		        UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		        animationCurve..ctor()

		        animationCurve.keys = local8
		        System.Int64 local21 = local4 * 28
		        local21 += 32
		        local21 += keys

		        [instruction error - managed method being called is null]

		        System.Single single = animationCurve.Evaluate(maxError) //(Single time)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        System.UInt32 local26 = local4 + 1
		        System.Int64 local28 = animationCurve * 28
		        local28 += 32
		        local28 += keys

		        [instruction error - managed method being called is null]
		        local28 = local21

		        [instruction error - managed method being called is null]
		        local28 = local21

		        [instruction error - managed method being called is null]
		        System.Int64 local32 = local26 * 28
		        local32 += 32
		        local32 += keys

		        [instruction error - managed method being called is null]
		        local32 = local21

		        [instruction error - managed method being called is null]
		        maxError = single

		        System.Single single2 = animationCurve.Evaluate(maxError) //(Single time)
		        maxError = single
		        single = single2

		        System.Single single3 = curve.Evaluate(maxError) //(Single time)
		        maxError = single

		        System.Single single4 = animationCurve.Evaluate(maxError) //(Single time)
		        maxError = single
		        single = single4

		        System.Single single5 = curve.Evaluate(maxError) //(Single time)
		        ulong local42 = 0

		        if (maxError <= local42)
                    goto INSN_18516B9EF
                endif
		        ulong local43 = 0

		        if (maxError <= local43)
                    goto INSN_18516B9EF
                endif
		        ulong local44 = 0

		        if (maxError <= local44)
                    goto INSN_18516B9EF
                endif

		        INSN_18516B9EF:
		    endif
            
		    return keys
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerUtilities
	static System.Void SetLoopFrame(System.Single time, UnityEngine.AnimationCurve curve)

		UnityEngine.Keyframe[] keys = curve.keys

		[instruction error - managed method being called is null]
		System.Int32 length = keys.Length
		System.Int32 local6 = length - 1
		length = local6
		System.Int64 local8 = length * 28
		local8 += 32
		local8 += keys

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 length2 = keys.Length
		System.Int32 local11 = length2 - 1
		length2 = local11
		System.Int64 local13 = length2 * 28
		local13 += 32
		local13 += keys

		[instruction error - managed method being called is null]

		System.Single single = UnityEngine.Mathf.Lerp(time, time, 0.5) //(Single a, Single b, Single t)
		time = single
		time = single

		[instruction error - managed method being called is null]
		System.Int32 length3 = keys.Length
		System.Int32 local18 = length3 - 1
		length3 = local18
		System.Int64 local20 = length3 * 28
		local20 += 32
		local20 += keys

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 length4 = keys.Length
		time = single
		System.Int32 local23 = length4 - 1
		length4 = local23
		System.Int64 local25 = length4 * 28
		local25 += 32
		local25 += keys

		[instruction error - managed method being called is null]
		time = single
		single = time

		System.Single single2 = UnityEngine.Mathf.Lerp(single, time, 0.5) //(Single a, Single b, Single t)
		time = single2
		time = single2

		[instruction error - managed method being called is null]
		System.Int32 length5 = keys.Length
		System.Int32 local30 = length5 - 1
		length5 = local30
		System.Int64 local32 = length5 * 28
		local32 += 32
		local32 += keys

		[instruction error - managed method being called is null]
		System.Int32 length6 = keys.Length
		System.Int32 local34 = length6 - 1
		length6 = local34
		System.Int64 local36 = length6 * 28
		local36 += 32
		local36 += keys

		[instruction error - managed method being called is null]

		curve.keys = keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerUtilities
	static System.Void SetTangentMode(UnityEngine.AnimationCurve curve)



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerUtilities
	static UnityEngine.Quaternion EnsureQuaternionContinuity(UnityEngine.Quaternion lastQ, UnityEngine.Quaternion q)
		ulong local2 = 0

		lastQ..ctor()

		System.Single single = UnityEngine.Mathf.Lerp()

		System.Single single2 = UnityEngine.Mathf.Lerp()

		System.Single single3 = UnityEngine.Mathf.Lerp()

		System.Single single4 = UnityEngine.Mathf.Lerp()

		lastQ..ctor(single, single2, single3, single4) //(Single x, Single y, Single z, Single w)

		System.Single single5 = UnityEngine.Mathf.Lerp()
		single = single5
		System.Single single6 = q.y

		System.Single single7 = UnityEngine.Mathf.Lerp(single6, single, 0.5) //(Single a, Single b, Single t)
		single2 = single7
		System.Single single8 = q.z

		System.Single single9 = UnityEngine.Mathf.Lerp(single8, single, 0.5) //(Single a, Single b, Single t)
		single3 = single9
		System.Single single10 = q.w

		System.Single single11 = UnityEngine.Mathf.Lerp(single10, single, 0.5) //(Single a, Single b, Single t)

		lastQ..ctor(single, single2, single3, single11) //(Single x, Single y, Single z, Single w)

		System.Single single12 = UnityEngine.Quaternion.Dot(lastQ, q) //(Quaternion a, Quaternion b)
		ulong local29 = 0
		single2 = single12

		System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot(single12) //(Single dot)

		if (isEqualUsingDot != False)
		else
		    ulong local33 = 0

		    System.Single single13 = UnityEngine.Mathf.Min(local33, 1) //(Single a, Single b)
		    single2 = single13
		    System.Single local36 = single2 * 57.29578
		endif
        

		System.Single single14 = UnityEngine.Quaternion.Dot(lastQ, local29) //(Quaternion a, Quaternion b)
		single = single14

		System.Boolean isEqualUsingDot2 = UnityEngine.Quaternion.IsEqualUsingDot(single14) //(Single dot)

		if (isEqualUsingDot2 != False)
            goto INSN_18516B5BE
        endif
		ulong local41 = 0

		System.Single single15 = UnityEngine.Mathf.Min(local41, 1) //(Single a, Single b)
		System.Single local44 = single15 * 57.29578

		INSN_18516B5BE:

		if (local36 <= local44)
            goto INSN_18516B5CC
        endif

		INSN_18516B5CC:
		lastQ.x = constant13
		return lastQ


