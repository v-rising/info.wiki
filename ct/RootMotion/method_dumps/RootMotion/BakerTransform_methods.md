Type: BakerTransform


	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void .ctor(UnityEngine.Transform transform, UnityEngine.Transform root, System.Boolean recordPosition, System.Boolean isRootNode)

		base..ctor()
		this.transform = transform
		this.isRootNode = 0
		this.recordPosition = recordPosition
		System.String empty = System.String.Empty
		this.relativePath = empty
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.posX = animationCurve
		UnityEngine.AnimationCurve animationCurve2 = new UnityEngine.AnimationCurve()

		animationCurve2..ctor()
		this.posY = animationCurve2
		UnityEngine.AnimationCurve animationCurve3 = new UnityEngine.AnimationCurve()

		animationCurve3..ctor()
		this.posZ = animationCurve3
		UnityEngine.AnimationCurve animationCurve4 = new UnityEngine.AnimationCurve()

		animationCurve4..ctor()
		this.rotX = animationCurve4
		UnityEngine.AnimationCurve animationCurve5 = new UnityEngine.AnimationCurve()

		animationCurve5..ctor()
		this.rotY = animationCurve5
		UnityEngine.AnimationCurve animationCurve6 = new UnityEngine.AnimationCurve()

		animationCurve6..ctor()
		this.rotZ = animationCurve6
		UnityEngine.AnimationCurve animationCurve7 = new UnityEngine.AnimationCurve()

		animationCurve7..ctor()
		this.rotW = animationCurve7



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void SetRelativeSpace(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)
		System.Single single = position.z
		this.relativePosition.z = single
		this.relativeRotation = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void SetCurves(UnityEngine.AnimationClip& clip)
		ulong local2 = 0

		if (this.recordPosition != local2)
		    System.String relativePath = this.relativePath

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posX = this.posX

		    .SetCurve(relativePath, typeFromHandle, "localPosition.x", posX) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		    System.String relativePath2 = this.relativePath

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posY = this.posY

		    .SetCurve(relativePath2, typeFromHandle2, "localPosition.y", posY) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		    System.String relativePath3 = this.relativePath

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posZ = this.posZ

		    .SetCurve(relativePath3, typeFromHandle3, "localPosition.z", posZ) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		endif
        
		System.String relativePath4 = this.relativePath

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotX = this.rotX

		.SetCurve(relativePath4, typeFromHandle4, "localRotation.x", rotX) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		System.String relativePath5 = this.relativePath

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotY = this.rotY

		.SetCurve(relativePath5, typeFromHandle5, "localRotation.y", rotY) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		System.String relativePath6 = this.relativePath

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotZ = this.rotZ

		.SetCurve(relativePath6, typeFromHandle6, "localRotation.z", rotZ) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		System.String relativePath7 = this.relativePath

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotW = this.rotW

		.SetCurve(relativePath7, typeFromHandle7, "localRotation.w", rotW) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		if (this.isRootNode == local2)
            goto INSN_18516AF20
        endif

		this.AddRootMotionCurves(clip) //(AnimationClip& clip)

		INSN_18516AF20:

		.EnsureQuaternionContinuity()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void AddRootMotionCurves(UnityEngine.AnimationClip& clip)
		ulong local2 = 0

		if (this.recordPosition != local2)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posX = this.posX

		    .SetCurve("", typeFromHandle, "MotionT.x", posX) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posY = this.posY

		    .SetCurve("", typeFromHandle2, "MotionT.y", posY) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    UnityEngine.AnimationCurve posZ = this.posZ

		    .SetCurve("", typeFromHandle3, "MotionT.z", posZ) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		endif
        

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotX = this.rotX

		.SetCurve("", typeFromHandle4, "MotionQ.x", rotX) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotY = this.rotY

		.SetCurve("", typeFromHandle5, "MotionQ.y", rotY) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotZ = this.rotZ

		.SetCurve("", typeFromHandle6, "MotionQ.z", rotZ) //(String relativePath, Type type, String propertyName, AnimationCurve curve)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		UnityEngine.AnimationCurve rotW = this.rotW

		.SetCurve("", typeFromHandle7, "MotionQ.w", rotW) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void Reset()
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.posX = animationCurve
		UnityEngine.AnimationCurve animationCurve2 = new UnityEngine.AnimationCurve()

		animationCurve2..ctor()
		this.posY = animationCurve2
		UnityEngine.AnimationCurve animationCurve3 = new UnityEngine.AnimationCurve()

		animationCurve3..ctor()
		this.posZ = animationCurve3
		UnityEngine.AnimationCurve animationCurve4 = new UnityEngine.AnimationCurve()

		animationCurve4..ctor()
		this.rotX = animationCurve4
		UnityEngine.AnimationCurve animationCurve5 = new UnityEngine.AnimationCurve()

		animationCurve5..ctor()
		this.rotY = animationCurve5
		UnityEngine.AnimationCurve animationCurve6 = new UnityEngine.AnimationCurve()

		animationCurve6..ctor()
		this.rotZ = animationCurve6
		UnityEngine.AnimationCurve animationCurve7 = new UnityEngine.AnimationCurve()

		animationCurve7..ctor()
		this.rotW = animationCurve7



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void ReduceKeyframes(System.Single maxError)
		ulong local2 = 0

		if (local2 < maxError)
		    UnityEngine.AnimationCurve rotX = this.rotX

		    UnityEngine.Keyframe[] reducedKeyframes = RootMotion.BakerUtilities.GetReducedKeyframes(rotX, maxError) //(AnimationCurve curve, Single maxError)

		    rotX.keys = reducedKeyframes

		    if (local2 < maxError)
		        UnityEngine.AnimationCurve rotY = this.rotY

		        UnityEngine.Keyframe[] reducedKeyframes2 = RootMotion.BakerUtilities.GetReducedKeyframes(rotY, maxError) //(AnimationCurve curve, Single maxError)

		        rotY.keys = reducedKeyframes2

		        if (local2 < maxError)
		            UnityEngine.AnimationCurve rotZ = this.rotZ

		            UnityEngine.Keyframe[] reducedKeyframes3 = RootMotion.BakerUtilities.GetReducedKeyframes(rotZ, maxError) //(AnimationCurve curve, Single maxError)

		            rotZ.keys = reducedKeyframes3

		            if (local2 < maxError)
		                UnityEngine.AnimationCurve rotW = this.rotW

		                UnityEngine.Keyframe[] reducedKeyframes4 = RootMotion.BakerUtilities.GetReducedKeyframes(rotW, maxError) //(AnimationCurve curve, Single maxError)

		                rotW.keys = reducedKeyframes4

		                if (local2 < maxError)
		                    UnityEngine.AnimationCurve posX = this.posX

		                    UnityEngine.Keyframe[] reducedKeyframes5 = RootMotion.BakerUtilities.GetReducedKeyframes(posX, maxError) //(AnimationCurve curve, Single maxError)

		                    posX.keys = reducedKeyframes5

		                    if (local2 < maxError)
		                        UnityEngine.AnimationCurve posY = this.posY

		                        UnityEngine.Keyframe[] reducedKeyframes6 = RootMotion.BakerUtilities.GetReducedKeyframes(posY, maxError) //(AnimationCurve curve, Single maxError)

		                        posY.keys = reducedKeyframes6

		                        if (local2 < maxError)
		                            UnityEngine.AnimationCurve posZ = this.posZ

		                            UnityEngine.Keyframe[] reducedKeyframes7 = RootMotion.BakerUtilities.GetReducedKeyframes(posZ, maxError) //(AnimationCurve curve, Single maxError)

		                            posZ.keys = reducedKeyframes7
		                        endif
                                
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void SetKeyframes(System.Single time)

		if (this.recordPosition != False)
		    UnityEngine.Transform transform = this.transform
		    ulong local3 = 0

		    UnityEngine.Vector3 localPosition = this.localPosition

		    if (this.isRootNode != False)
		        UnityEngine.Transform transform2 = this.transform

		        UnityEngine.Vector3 position = this.position
		    endif
            
		    UnityEngine.AnimationCurve posX = this.posX

		    System.Int32 int32 = posX.AddKey(time, local3) //(Single time, Single value)
		    UnityEngine.AnimationCurve posY = this.posY

		    System.Int32 int322 = posY.AddKey(time, local3) //(Single time, Single value)
		    UnityEngine.AnimationCurve posZ = this.posZ

		    System.Int32 int323 = posZ.AddKey(time, local3) //(Single time, Single value)
		endif
        
		UnityEngine.Transform transform3 = this.transform

		UnityEngine.Quaternion localRotation = this.localRotation

		if (this.isRootNode == False)
            goto INSN_18516B0EE
        endif

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform transform4 = this.transform
		ulong local27 = 0

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		INSN_18516B0EE:
		UnityEngine.AnimationCurve rotX = this.rotX

		System.Int32 int324 = rotX.AddKey(time, local27) //(Single time, Single value)
		UnityEngine.AnimationCurve rotY = this.rotY

		System.Int32 int325 = rotY.AddKey(time, local27) //(Single time, Single value)
		UnityEngine.AnimationCurve rotZ = this.rotZ

		System.Int32 int326 = rotZ.AddKey(time, local27) //(Single time, Single value)
		UnityEngine.AnimationCurve rotW = this.rotW

		System.Int32 int327 = rotW.AddKey(time, local27) //(Single time, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerTransform
	System.Void AddLoopFrame(System.Single time)

		if (this.recordPosition != False)

		    if (this.isRootNode == False)
		        UnityEngine.AnimationCurve posX = this.posX

		        UnityEngine.Keyframe[] keys = posX.keys

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = posX.AddKey()
		        UnityEngine.AnimationCurve posY = this.posY

		        UnityEngine.Keyframe[] keys2 = posY.keys

		        [instruction error - managed method being called is null]

		        System.Int32 int322 = posY.AddKey()
		        UnityEngine.AnimationCurve posZ = this.posZ

		        UnityEngine.Keyframe[] keys3 = posZ.keys

		        [instruction error - managed method being called is null]

		        System.Int32 int323 = posZ.AddKey()
		    endif
            
		    UnityEngine.AnimationCurve rotX = this.rotX

		    UnityEngine.Keyframe[] keys4 = rotX.keys

		    [instruction error - managed method being called is null]

		    System.Int32 int324 = rotX.AddKey()
		    UnityEngine.AnimationCurve rotY = this.rotY

		    UnityEngine.Keyframe[] keys5 = rotY.keys

		    [instruction error - managed method being called is null]

		    System.Int32 int325 = rotY.AddKey()
		    UnityEngine.AnimationCurve rotZ = this.rotZ

		    UnityEngine.Keyframe[] keys6 = rotZ.keys

		    [instruction error - managed method being called is null]

		    System.Int32 int326 = rotZ.AddKey()
		    UnityEngine.AnimationCurve rotW = this.rotW

		    UnityEngine.Keyframe[] keys7 = rotW.keys

		    [instruction error - managed method being called is null]

		    System.Int32 int327 = rotW.AddKey()
		    return
		    throw new System.NullReferenceException()


