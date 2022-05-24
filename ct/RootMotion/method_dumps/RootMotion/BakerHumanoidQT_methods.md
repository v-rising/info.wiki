Type: BakerHumanoidQT


	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void .ctor(System.String name)

		base..ctor()

		System.String string = System.String.Concat(name, "Q.x") //(String str0, String str1)
		this.Qx = string

		System.String string2 = System.String.Concat(name, "Q.y") //(String str0, String str1)
		this.Qy = string2

		System.String string3 = System.String.Concat(name, "Q.z") //(String str0, String str1)
		this.Qz = string3

		System.String string4 = System.String.Concat(name, "Q.w") //(String str0, String str1)
		this.Qw = string4

		System.String string5 = System.String.Concat(name, "T.x") //(String str0, String str1)
		this.Tx = string5

		System.String string6 = System.String.Concat(name, "T.y") //(String str0, String str1)
		this.Ty = string6

		System.String string7 = System.String.Concat(name, "T.z") //(String str0, String str1)
		this.Tz = string7

		this.Reset()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void .ctor(UnityEngine.Transform transform, UnityEngine.AvatarIKGoal goal, System.String name)
		System.Int32 local4 = goal.value__

		base..ctor()
		this.transform = transform
		this.goal = local4

		System.String string = System.String.Concat(name, "Q.x") //(String str0, String str1)
		this.Qx = string

		System.String string2 = System.String.Concat(name, "Q.y") //(String str0, String str1)
		this.Qy = string2

		System.String string3 = System.String.Concat(name, "Q.z") //(String str0, String str1)
		this.Qz = string3

		System.String string4 = System.String.Concat(name, "Q.w") //(String str0, String str1)
		this.Qw = string4

		System.String string5 = System.String.Concat(name, "T.x") //(String str0, String str1)
		this.Tx = string5

		System.String string6 = System.String.Concat(name, "T.y") //(String str0, String str1)
		this.Ty = string6

		System.String string7 = System.String.Concat(name, "T.z") //(String str0, String str1)
		this.Tz = string7

		this.Reset()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void Reset()
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.rotX = animationCurve
		UnityEngine.AnimationCurve animationCurve2 = new UnityEngine.AnimationCurve()

		animationCurve2..ctor()
		this.rotY = animationCurve2
		UnityEngine.AnimationCurve animationCurve3 = new UnityEngine.AnimationCurve()

		animationCurve3..ctor()
		this.rotZ = animationCurve3
		UnityEngine.AnimationCurve animationCurve4 = new UnityEngine.AnimationCurve()

		animationCurve4..ctor()
		this.rotW = animationCurve4
		UnityEngine.AnimationCurve animationCurve5 = new UnityEngine.AnimationCurve()

		animationCurve5..ctor()
		this.posX = animationCurve5
		UnityEngine.AnimationCurve animationCurve6 = new UnityEngine.AnimationCurve()

		animationCurve6..ctor()
		this.posY = animationCurve6
		UnityEngine.AnimationCurve animationCurve7 = new UnityEngine.AnimationCurve()

		animationCurve7..ctor()
		this.posZ = animationCurve7

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.lastQSet = False
		this.lastQ = constant20
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void SetIKKeyframes(System.Single time, UnityEngine.Avatar avatar, System.Single humanScale, UnityEngine.Vector3 bodyPosition, UnityEngine.Quaternion bodyRotation)
		UnityEngine.AvatarIKGoal goal = this.goal
		RootMotion.TQ tQ = new RootMotion.TQ()

		tQ..ctor()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = tQ.position
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation = tQ.rotation
		RootMotion.TQ tQ2 = new RootMotion.TQ()

		tQ2..ctor()
		System.Int32 local19 = goal.value__
		time = humanScale

		RootMotion.TQ iKGoalTQ = RootMotion.AvatarUtility.GetIKGoalTQ()

		if (this.lastQSet != False)

		    UnityEngine.Quaternion quaternion = RootMotion.BakerUtilities.EnsureQuaternionContinuity()
		endif
        
		UnityEngine.AnimationCurve rotX = this.rotX
		this.lastQSet = True
		this.lastQ = humanScale

		System.Int32 int32 = rotX.AddKey(time, time) //(Single time, Single value)
		UnityEngine.AnimationCurve rotY = this.rotY

		System.Int32 int322 = rotY.AddKey()
		UnityEngine.AnimationCurve rotZ = this.rotZ

		System.Int32 int323 = rotZ.AddKey(time, humanScale) //(Single time, Single value)
		UnityEngine.AnimationCurve rotW = this.rotW

		System.Int32 int324 = rotW.AddKey(time, humanScale) //(Single time, Single value)
		UnityEngine.AnimationCurve posX = this.posX

		System.Int32 int325 = posX.AddKey(time, humanScale) //(Single time, Single value)
		UnityEngine.AnimationCurve posY = this.posY

		System.Int32 int326 = posY.AddKey(time, humanScale) //(Single time, Single value)
		UnityEngine.AnimationCurve posZ = this.posZ

		System.Int32 int327 = posZ.AddKey(time, humanScale) //(Single time, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void SetKeyframes(System.Single time, UnityEngine.Vector3 pos, UnityEngine.Quaternion rot)
		UnityEngine.AnimationCurve rotX = this.rotX

		System.Int32 int32 = rotX.AddKey()
		UnityEngine.AnimationCurve rotY = this.rotY

		System.Int32 int322 = rotY.AddKey()
		UnityEngine.AnimationCurve rotZ = this.rotZ

		System.Int32 int323 = rotZ.AddKey()
		UnityEngine.AnimationCurve rotW = this.rotW

		System.Int32 int324 = rotW.AddKey()
		UnityEngine.AnimationCurve posX = this.posX
		System.Single single = pos.z

		System.Int32 int325 = posX.AddKey()
		UnityEngine.AnimationCurve posY = this.posY
		System.Single single2 = pos.z

		System.Int32 int326 = posY.AddKey()
		UnityEngine.AnimationCurve posZ = this.posZ
		System.Single single3 = pos.z

		System.Int32 int327 = posZ.AddKey(time, single3) //(Single time, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void MoveLastKeyframes(System.Single time)
		UnityEngine.AnimationCurve rotX = this.rotX

		this.MoveLastKeyframe(time, rotX) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotY = this.rotY

		this.MoveLastKeyframe(time, rotY) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotZ = this.rotZ

		this.MoveLastKeyframe(time, rotZ) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotW = this.rotW

		this.MoveLastKeyframe(time, rotW) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posX = this.posX

		this.MoveLastKeyframe(time, posX) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posY = this.posY

		this.MoveLastKeyframe(time, posY) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posZ = this.posZ

		this.MoveLastKeyframe(time, posZ) //(Single time, AnimationCurve curve)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void SetLoopFrame(System.Single time)
		UnityEngine.AnimationCurve rotX = this.rotX

		RootMotion.BakerUtilities.SetLoopFrame(time, rotX) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotY = this.rotY

		RootMotion.BakerUtilities.SetLoopFrame(time, rotY) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotZ = this.rotZ

		RootMotion.BakerUtilities.SetLoopFrame(time, rotZ) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve rotW = this.rotW

		RootMotion.BakerUtilities.SetLoopFrame(time, rotW) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posX = this.posX

		RootMotion.BakerUtilities.SetLoopFrame(time, posX) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posY = this.posY

		RootMotion.BakerUtilities.SetLoopFrame(time, posY) //(Single time, AnimationCurve curve)
		UnityEngine.AnimationCurve posZ = this.posZ

		RootMotion.BakerUtilities.SetLoopFrame(time, posZ) //(Single time, AnimationCurve curve)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void MoveLastKeyframe(System.Single time, UnityEngine.AnimationCurve curve)

		UnityEngine.Keyframe[] keys = curve.keys
		System.Int32 length = keys.Length
		System.Int32 local6 = length - 1
		System.Int64 local8 = local6 * 28
		local8 += 32
		local8 += keys

		[instruction error - managed method being called is null]

		curve.keys = keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BakerHumanoidQT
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

	Declaring Type: RootMotion.BakerHumanoidQT
	System.Void SetCurves(UnityEngine.AnimationClip& clip, System.Single maxError, System.Single lengthMlp)
		UnityEngine.AnimationCurve rotX = this.rotX
		maxError = lengthMlp

		this.MultiplyLength(rotX, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve rotY = this.rotY
		maxError = lengthMlp

		this.MultiplyLength(rotY, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve rotZ = this.rotZ
		maxError = lengthMlp

		this.MultiplyLength(rotZ, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve rotW = this.rotW
		maxError = lengthMlp

		this.MultiplyLength(rotW, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve posX = this.posX
		maxError = lengthMlp

		this.MultiplyLength(posX, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve posY = this.posY
		maxError = lengthMlp

		this.MultiplyLength(posY, maxError) //(AnimationCurve curve, Single mlp)
		UnityEngine.AnimationCurve posZ = this.posZ
		maxError = lengthMlp

		this.MultiplyLength(posZ, maxError) //(AnimationCurve curve, Single mlp)
		ulong local18 = 0

		if (local18 < maxError)
		    UnityEngine.AnimationCurve rotX2 = this.rotX

		    UnityEngine.Keyframe[] reducedKeyframes = RootMotion.BakerUtilities.GetReducedKeyframes(rotX2, maxError) //(AnimationCurve curve, Single maxError)

		    rotX2.keys = reducedKeyframes

		    if (local18 < maxError)
		        UnityEngine.AnimationCurve rotY2 = this.rotY

		        UnityEngine.Keyframe[] reducedKeyframes2 = RootMotion.BakerUtilities.GetReducedKeyframes(rotY2, maxError) //(AnimationCurve curve, Single maxError)

		        rotY2.keys = reducedKeyframes2

		        if (local18 < maxError)
		            UnityEngine.AnimationCurve rotZ2 = this.rotZ

		            UnityEngine.Keyframe[] reducedKeyframes3 = RootMotion.BakerUtilities.GetReducedKeyframes(rotZ2, maxError) //(AnimationCurve curve, Single maxError)

		            rotZ2.keys = reducedKeyframes3

		            if (local18 < maxError)
		                UnityEngine.AnimationCurve rotW2 = this.rotW

		                UnityEngine.Keyframe[] reducedKeyframes4 = RootMotion.BakerUtilities.GetReducedKeyframes(rotW2, maxError) //(AnimationCurve curve, Single maxError)

		                rotW2.keys = reducedKeyframes4

		                if (local18 < maxError)
		                    UnityEngine.AnimationCurve posX2 = this.posX

		                    UnityEngine.Keyframe[] reducedKeyframes5 = RootMotion.BakerUtilities.GetReducedKeyframes(posX2, maxError) //(AnimationCurve curve, Single maxError)

		                    posX2.keys = reducedKeyframes5

		                    if (local18 < maxError)
		                        UnityEngine.AnimationCurve posY2 = this.posY

		                        UnityEngine.Keyframe[] reducedKeyframes6 = RootMotion.BakerUtilities.GetReducedKeyframes(posY2, maxError) //(AnimationCurve curve, Single maxError)

		                        posY2.keys = reducedKeyframes6

		                        if (local18 < maxError)
		                            UnityEngine.AnimationCurve posZ2 = this.posZ

		                            UnityEngine.Keyframe[] reducedKeyframes7 = RootMotion.BakerUtilities.GetReducedKeyframes(posZ2, maxError) //(AnimationCurve curve, Single maxError)

		                            posZ2.keys = reducedKeyframes7
		                        endif
                                
		                        System.String empty = System.String.Empty

		                        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve rotX3 = this.rotX
		                        ulong local51 = 0
		                        System.String string = this.Qx

		                        .SetCurve(empty, typeFromHandle, string, rotX3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty2 = System.String.Empty

		                        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve rotY3 = this.rotY
		                        System.String string2 = this.Qy

		                        .SetCurve(empty2, typeFromHandle2, string2, rotY3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty3 = System.String.Empty

		                        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve rotZ3 = this.rotZ
		                        System.String string3 = this.Qz

		                        .SetCurve(empty3, typeFromHandle3, string3, rotZ3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty4 = System.String.Empty

		                        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve rotW3 = this.rotW
		                        System.String string4 = this.Qw

		                        .SetCurve(empty4, typeFromHandle4, string4, rotW3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty5 = System.String.Empty

		                        System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve posX3 = this.posX
		                        System.String string5 = this.Tx

		                        .SetCurve(empty5, typeFromHandle5, string5, posX3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty6 = System.String.Empty

		                        System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve posY3 = this.posY
		                        System.String string6 = this.Ty

		                        .SetCurve(empty6, typeFromHandle6, string6, posY3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        System.String empty7 = System.String.Empty

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Animator' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		                        UnityEngine.AnimationCurve posZ3 = this.posZ
		                        System.String string7 = this.Tz

		                        .SetCurve(empty7, typeFromHandle7, string7, posZ3) //(String relativePath, Type type, String propertyName, AnimationCurve curve)
		                        return
		                        throw new System.NullReferenceException()


