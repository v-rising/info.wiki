Type: BakerMuscle


	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void .ctor(System.Int32 muscleIndex)
		this.muscleIndex = 4294967295

		base..ctor()
		ulong local3 = 0
		this.muscleIndex = muscleIndex

		System.String[] muscleName = UnityEngine.HumanTrait.MuscleName
		System.String string = muscleName[muscleIndex]

		System.String string2 = this.MuscleNameToPropertyName(string) //(String n)
		this.propertyName = string2
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.curve = animationCurve
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.String MuscleNameToPropertyName(System.String n)

		System.Boolean boolean = System.String.Equals(n, "Left Index 1 Stretched") //(String a, String b)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.Equals(n, "Left Index 2 Stretched") //(String a, String b)

		    if (boolean2 == False)

		        System.Boolean boolean3 = System.String.Equals(n, "Left Index 3 Stretched") //(String a, String b)

		        if (boolean3 == False)

		            System.Boolean boolean4 = System.String.Equals(n, "Left Middle 1 Stretched") //(String a, String b)

		            if (boolean4 == False)

		                System.Boolean boolean5 = System.String.Equals(n, "Left Middle 2 Stretched") //(String a, String b)

		                if (boolean5 == False)

		                    System.Boolean boolean6 = System.String.Equals(n, "Left Middle 3 Stretched") //(String a, String b)

		                    if (boolean6 == False)

		                        System.Boolean boolean7 = System.String.Equals(n, "Left Ring 1 Stretched") //(String a, String b)

		                        if (boolean7 == False)

		                            System.Boolean boolean8 = System.String.Equals(n, "Left Ring 2 Stretched") //(String a, String b)

		                            if (boolean8 == False)

		                                System.Boolean boolean9 = System.String.Equals(n, "Left Ring 3 Stretched") //(String a, String b)

		                                if (boolean9 == False)

		                                    System.Boolean boolean10 = System.String.Equals(n, "Left Little 1 Stretched") //(String a, String b)

		                                    if (boolean10 == False)

		                                        System.Boolean boolean11 = System.String.Equals(n, "Left Little 2 Stretched") //(String a, String b)

		                                        if (boolean11 == False)

		                                            System.Boolean boolean12 = System.String.Equals(n, "Left Little 3 Stretched") //(String a, String b)

		                                            if (boolean12 == False)

		                                                System.Boolean boolean13 = System.String.Equals(n, "Left Thumb 1 Stretched") //(String a, String b)

		                                                if (boolean13 == False)

		                                                    System.Boolean boolean14 = System.String.Equals(n, "Left Thumb 2 Stretched") //(String a, String b)

		                                                    if (boolean14 == False)

		                                                        System.Boolean boolean15 = System.String.Equals(n, "Left Thumb 3 Stretched") //(String a, String b)

		                                                        if (boolean15 == False)

		                                                            System.Boolean boolean16 = System.String.Equals(n, "Left Index Spread") //(String a, String b)

		                                                            if (boolean16 == False)

		                                                                System.Boolean boolean17 = System.String.Equals(n, "Left Middle Spread") //(String a, String b)

		                                                                if (boolean17 == False)

		                                                                    System.Boolean boolean18 = System.String.Equals(n, "Left Ring Spread") //(String a, String b)

		                                                                    if (boolean18 == False)

		                                                                        System.Boolean boolean19 = System.String.Equals(n, "Left Little Spread") //(String a, String b)

		                                                                        if (boolean19 == False)

		                                                                            System.Boolean boolean20 = System.String.Equals(n, "Left Thumb Spread") //(String a, String b)

		                                                                            if (boolean20 == False)

		                                                                                System.Boolean boolean21 = System.String.Equals(n, "Right Index 1 Stretched") //(String a, String b)

		                                                                                if (boolean21 == False)

		                                                                                    System.Boolean boolean22 = System.String.Equals(n, "Right Index 2 Stretched") //(String a, String b)

		                                                                                    if (boolean22 == False)

		                                                                                        System.Boolean boolean23 = System.String.Equals(n, "Right Index 3 Stretched") //(String a, String b)

		                                                                                        if (boolean23 == False)

		                                                                                            System.Boolean boolean24 = System.String.Equals(n, "Right Middle 1 Stretched") //(String a, String b)

		                                                                                            if (boolean24 == False)

		                                                                                                System.Boolean boolean25 = System.String.Equals(n, "Right Middle 2 Stretched") //(String a, String b)

		                                                                                                if (boolean25 == False)

		                                                                                                    System.Boolean boolean26 = System.String.Equals(n, "Right Middle 3 Stretched") //(String a, String b)

		                                                                                                    if (boolean26 == False)

		                                                                                                        System.Boolean boolean27 = System.String.Equals(n, "Right Ring 1 Stretched") //(String a, String b)

		                                                                                                        if (boolean27 == False)

		                                                                                                            System.Boolean boolean28 = System.String.Equals(n, "Right Ring 2 Stretched") //(String a, String b)

		                                                                                                            if (boolean28 == False)

		                                                                                                                System.Boolean boolean29 = System.String.Equals(n, "Right Ring 3 Stretched") //(String a, String b)

		                                                                                                                if (boolean29 == False)

		                                                                                                                    System.Boolean boolean30 = System.String.Equals(n, "Right Little 1 Stretched") //(String a, String b)

		                                                                                                                    if (boolean30 == False)

		                                                                                                                        System.Boolean boolean31 = System.String.Equals(n, "Right Little 2 Stretched") //(String a, String b)

		                                                                                                                        if (boolean31 == False)

		                                                                                                                            System.Boolean boolean32 = System.String.Equals(n, "Right Little 3 Stretched") //(String a, String b)

		                                                                                                                            if (boolean32 == False)

		                                                                                                                                System.Boolean boolean33 = System.String.Equals(n, "Right Thumb 1 Stretched") //(String a, String b)

		                                                                                                                                if (boolean33 == False)

		                                                                                                                                    System.Boolean boolean34 = System.String.Equals(n, "Right Thumb 2 Stretched") //(String a, String b)

		                                                                                                                                    if (boolean34 == False)

		                                                                                                                                        System.Boolean boolean35 = System.String.Equals(n, "Right Thumb 3 Stretched") //(String a, String b)

		                                                                                                                                        if (boolean35 == False)

		                                                                                                                                            System.Boolean boolean36 = System.String.Equals(n, "Right Index Spread") //(String a, String b)

		                                                                                                                                            if (boolean36 == False)

		                                                                                                                                                System.Boolean boolean37 = System.String.Equals(n, "Right Middle Spread") //(String a, String b)

		                                                                                                                                                if (boolean37 == False)

		                                                                                                                                                    System.Boolean boolean38 = System.String.Equals(n, "Right Ring Spread") //(String a, String b)

		                                                                                                                                                    if (boolean38 == False)

		                                                                                                                                                        System.Boolean boolean39 = System.String.Equals(n, "Right Little Spread") //(String a, String b)

		                                                                                                                                                        if (boolean39 == False)

		                                                                                                                                                            System.Boolean boolean40 = System.String.Equals(n, "Right Thumb Spread") //(String a, String b)
		                                                                                                                                                            return n
		                                                                                                                                                        endif
                                                                                                                                                                
		                                                                                                                                                        return "RightHand.Little.Spread"
		                                                                                                                                                    endif
                                                                                                                                                            
		                                                                                                                                                    return "RightHand.Ring.Spread"
		                                                                                                                                                endif
                                                                                                                                                        
		                                                                                                                                                return "RightHand.Middle.Spread"
		                                                                                                                                            endif
                                                                                                                                                    
		                                                                                                                                            return "RightHand.Index.Spread"
		                                                                                                                                        endif
                                                                                                                                                
		                                                                                                                                        return "RightHand.Thumb.3 Stretched"
		                                                                                                                                    endif
                                                                                                                                            
		                                                                                                                                    return "RightHand.Thumb.2 Stretched"
		                                                                                                                                endif
                                                                                                                                        
		                                                                                                                                return "RightHand.Thumb.1 Stretched"
		                                                                                                                            endif
                                                                                                                                    
		                                                                                                                            return "RightHand.Little.3 Stretched"
		                                                                                                                        endif
                                                                                                                                
		                                                                                                                        return "RightHand.Little.2 Stretched"
		                                                                                                                    endif
                                                                                                                            
		                                                                                                                    return "RightHand.Little.1 Stretched"
		                                                                                                                endif
                                                                                                                        
		                                                                                                                return "RightHand.Ring.3 Stretched"
		                                                                                                            endif
                                                                                                                    
		                                                                                                            return "RightHand.Ring.2 Stretched"
		                                                                                                        endif
                                                                                                                
		                                                                                                        return "RightHand.Ring.1 Stretched"
		                                                                                                    endif
                                                                                                            
		                                                                                                    return "RightHand.Middle.3 Stretched"
		                                                                                                endif
                                                                                                        
		                                                                                                return "RightHand.Middle.2 Stretched"
		                                                                                            endif
                                                                                                    
		                                                                                            return "RightHand.Middle.1 Stretched"
		                                                                                        endif
                                                                                                
		                                                                                        return "RightHand.Index.3 Stretched"
		                                                                                    endif
                                                                                            
		                                                                                    return "RightHand.Index.2 Stretched"
		                                                                                endif
                                                                                        
		                                                                                return "RightHand.Index.1 Stretched"
		                                                                            endif
                                                                                    
		                                                                            return "LeftHand.Thumb.Spread"
		                                                                        endif
                                                                                
		                                                                        return "LeftHand.Little.Spread"
		                                                                    endif
                                                                            
		                                                                    return "LeftHand.Ring.Spread"
		                                                                endif
                                                                        
		                                                                return "LeftHand.Middle.Spread"
		                                                            endif
                                                                    
		                                                            return "LeftHand.Index.Spread"
		                                                        endif
                                                                
		                                                        return "LeftHand.Thumb.3 Stretched"
		                                                    endif
                                                            
		                                                    return "LeftHand.Thumb.2 Stretched"
		                                                endif
                                                        
		                                                return "LeftHand.Thumb.1 Stretched"
		                                            endif
                                                    
		                                            return "LeftHand.Little.3 Stretched"
		                                        endif
                                                
		                                        return "LeftHand.Little.2 Stretched"
		                                    endif
                                            
		                                    return "LeftHand.Little.1 Stretched"
		                                endif
                                        
		                                return "LeftHand.Ring.3 Stretched"
		                            endif
                                    
		                            return "LeftHand.Ring.2 Stretched"
		                        endif
                                
		                        return "LeftHand.Ring.1 Stretched"
		                    endif
                            
		                    return "LeftHand.Middle.3 Stretched"
		                endif
                        
		                return "LeftHand.Middle.2 Stretched"
		            endif
                    
		            return "LeftHand.Middle.1 Stretched"
		        endif
                
		        return "LeftHand.Index.3 Stretched"
		    endif
            
		    return "LeftHand.Index.2 Stretched"
		endif
        
		return "LeftHand.Index.1 Stretched"



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void MultiplyLength(UnityEngine.AnimationCurve curve, System.Single mlp)

		UnityEngine.Keyframe[] keys = curve.keys
		ulong local5 = 0
		System.Int32 length = keys.Length

		if (local5 < length)
		    System.Int64 local7 = local5 * 28
		     += local7

		    [instruction error - managed method being called is null]
		     += local7

		    [instruction error - managed method being called is null]
		    local5 += 1
		endif
        

		curve.keys = keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void SetCurves(UnityEngine.AnimationClip& clip, System.Single maxError, System.Single lengthMlp)
		UnityEngine.AnimationCurve curve = this.curve

		UnityEngine.Keyframe[] keys = curve.keys
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 length = keys.Length

		if (local8 < length)
		    System.Int64 local10 = local7 * 28
		     += local10

		    [instruction error - managed method being called is null]
		     += local10

		    [instruction error - managed method being called is null]
		    local7 += 1
		endif
        

		curve.keys = keys
		ulong local14 = 0

		if (local14 >= maxError)
            goto INSN_18516A20F
        endif
		UnityEngine.AnimationCurve curve2 = this.curve

		UnityEngine.Keyframe[] reducedKeyframes = RootMotion.BakerUtilities.GetReducedKeyframes(curve2, maxError) //(AnimationCurve curve, Single maxError)

		curve2.keys = reducedKeyframes

		INSN_18516A20F:
		System.String empty = System.String.Empty

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve curve3 = this.curve
		System.String propertyName = this.propertyName

		.SetCurve(empty, typeFromHandle, propertyName, curve3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void Reset()
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.curve = animationCurve



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void SetKeyframe(System.Single time, System.Single[] muscles)
		UnityEngine.AnimationCurve curve = this.curve
		System.Int32 muscleIndex = this.muscleIndex
		System.Single single = muscles[muscleIndex]

		System.Int32 int32 = curve.AddKey(time, single) //(Single time, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerMuscle
	System.Void SetLoopFrame(System.Single time)
		UnityEngine.AnimationCurve curve = this.curve

		RootMotion.BakerUtilities.SetLoopFrame(time, curve) //(Single time, AnimationCurve curve)
		return


