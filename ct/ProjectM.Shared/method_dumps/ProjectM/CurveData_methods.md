Type: CurveData


	Generated Pseudocode:

	Declaring Type: ProjectM.CurveData
	System.Single EvaluateSegment(System.Int32 index, System.Single t)

		if (index < 31)
		    ProjectM.CurveData/<segments_a>e__FixedBuffer local3 = t * this.segments_a
		    ProjectM.CurveData/<segments_b>e__FixedBuffer local4 = t * this.segments_b
		    ProjectM.CurveData/<segments_c>e__FixedBuffer local5 = t * this.segments_c
		    return local3
		endif
        

		UnityEngine.Debug.LogError("index >= MAX_SEGMENTS_COUNT in EvaluateSegment.") //(Object message)
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveData
	System.Single Evaluate(System.Single t, System.Single duration, System.Boolean clamp)

		if (clamp != False)

		    if ("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment." >= 32)
                goto INSN_182D2C474
            endif

		    [instruction error - managed method being called is null]

		    if ("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment." == 0)

		        if (t > duration)
		        endif
                
		        t = duration
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local6 = 0

		    if ("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment." != 0)
                goto INSN_182D2C44E
            endif

		    if (local6 <= t)
                goto INSN_182D2C451
            endif

		    INSN_182D2C44E:
		endif
        

		System.Single single = this.Evaluate(t) //(Single t)
		return single

		INSN_182D2C474:

		UnityEngine.Debug.LogError("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment.") //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveData
	System.Single Evaluate(System.Single t)

		if (constant5 > 1)

		    if ("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment." < 32)
		        ProjectM.CurveData/<keyFrames_Time>e__FixedBuffer keyFrames_Time = this.keyFrames_Time

		        if (t > )
		            UnityEngine.WrapMode postWrapMode = this.postWrapMode

		            if (postWrapMode == 1)
                        goto INSN_182D2C36B
                    endif

		            if (postWrapMode == 8)
                        goto INSN_182D2C36B
                    endif

		            if (postWrapMode != 2)
                        goto INSN_182D2C324
                    endif
		        endif
                

		        while (keyFrames_Time > t)
		            UnityEngine.WrapMode preWrapMode = this.preWrapMode

		            if (preWrapMode == 1)
                        goto INSN_182D2C376
                    endif

		            if (preWrapMode == 8)
                        goto INSN_182D2C376
                    endif

		            if (preWrapMode == 2)
		            endif
                    
		            ulong local5 = 0

		            if ( >= t)
                        goto INSN_182D2C2F8
                    endif
		            System.Int32 1 = 1

		            if (constant15 >= t)
                        goto INSN_182D2C2F8
                    endif
		            local5 += 2

		            if (constant15 >= t)
                        goto INSN_182D2C2F8
                    endif
		            System.Int32 1 = 1

		            if (constant15 >= t)
                        goto INSN_182D2C2F8
                    endif
		            local5 += 2
		            local5 += 4

		            if (local5 >= )
                        goto INSN_182D2C2F8
                    endif

		            if (constant18 >= t)
                        goto INSN_182D2C2F8
                    endif
		            local5 += 1
		            local5 += 1

		            INSN_182D2C2F8:

		            System.Single single = this.EvaluateSegment(local5, t) //(Int32 index, Single t)
		            return single

		            INSN_182D2C324:

		            if (preWrapMode == 4)
		            endwhile
                    
		            goto INSN_182D2C26E
                    

		            INSN_182D2C36B:

		            INSN_182D2C376:
		        endif
                

		        UnityEngine.Debug.LogError("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment.") //(Object message)
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveData
	UnityEngine.AnimationCurve ToAnimationCurve(System.Boolean flipY)
		ulong local2 = 0
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		UnityEngine.WrapMode preWrapMode = this.preWrapMode

		animationCurve.preWrapMode = preWrapMode
		UnityEngine.WrapMode postWrapMode = this.postWrapMode

		animationCurve.postWrapMode = postWrapMode

		if (constant8 < 32)
		    ulong local9 = 0

		    if (constant8 > 0)
		        ulong local10 = 0

		        if (flipY != False)
		        else
		        endif
                

		        [instruction error - managed method being called is null]

		        if (flipY == False)
                    goto INSN_182D2CE2A
                endif

		        INSN_182D2CE2A:

		        [instruction error - managed method being called is null]

		        if (flipY == False)
                    goto INSN_182D2CE50
                endif

		        INSN_182D2CE50:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = animationCurve.AddKey(local10) //(Keyframe key)
		        local9 += 1
		         += 4
		    endif
            
		    return animationCurve
		endif
        

		UnityEngine.Debug.LogError("index >= MAX_KEY_FRAME_COUNT in EvaluateSegment.") //(Object message)
		return animationCurve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveData
	static ProjectM.CurveData FromAnimationCurve(UnityEngine.AnimationCurve animationCurve)
		ulong local3 = 0

		UnityEngine.WrapMode postWrapMode = il2cppMethodInfo.postWrapMode

		UnityEngine.WrapMode preWrapMode = il2cppMethodInfo.preWrapMode

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = preWrapMode.

		[instruction error - managed method being called is null]
		  = preWrapMode.
		System.Int64 local11 = 32

		System.String string = System.String.Format("animationCurve.keys.Length: {0} is above MAX_KEY_FRAME_COUNT: {1}.", local10, local12) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local16 = 0

		if (local11 > 0)

		    [instruction error - managed method being called is null]
		    System.Int64 local19 = local16 * 28
		    local16 += local19

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    il2cppMethodInfo += local19

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    il2cppMethodInfo += local19

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    il2cppMethodInfo += local19

		    [instruction error - managed method being called is null]
		    local16 += 1
		     += 4
		endif
        
		System.UInt32 local26 = local11 - 1

		if (local26 <= 0)
            goto INSN_182D2CB64
        endif

		[instruction error - managed method being called is null]
		System.Int64 local29 = local16 * 28

		[instruction error - managed method being called is null]
		local16 += 1
		System.Int64 local30 = local16 * 28

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single local37 =  * 3
		  = local37 * .
		  = local37 * .
		System.Single local38 =  * 6
		System.Single local39 =  * 2
		System.Single local40 = local39 * 3
		  = local40 * .
		System.Single local41 = local37 * 3
		local40 = local38
		local16 += 1
		 += 4

		INSN_182D2CB64:
		System.Int64 local42 = 7
		animationCurve. = 0
		animationCurve. = local40
		animationCurve. = 0
		animationCurve. = local40
		animationCurve. = 0
		animationCurve. = local40
		animationCurve. = 0
		animationCurve. = local40

		if (local16 != local11)
            goto INSN_182D2CB71
        endif
		animationCurve. = 0
		animationCurve.m_Ptr = local40
		animationCurve. = 0
		animationCurve. = local40
		animationCurve. = 0
		animationCurve. = local40
		animationCurve. = 0
		animationCurve. = local42
		animationCurve. = local42
		return animationCurve
		throw new System.NullReferenceException()


