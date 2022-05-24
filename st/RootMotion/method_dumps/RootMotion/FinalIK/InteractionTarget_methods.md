Type: InteractionTarget


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page10.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_interaction_target.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenTutorial1()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=r5jiZnsDH3M") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenTutorial2()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=eP9-zycoHLk") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenTutorial3()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=sQfB2RcT1T4&index=14&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void OpenTutorial4()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=-TDZpNjt2mk&index=15&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Single GetValue(RootMotion.FinalIK.InteractionObject/WeightCurve/Type curveType)
		RootMotion.FinalIK.InteractionTarget/Multiplier[] multipliers = this.multipliers
		ulong local3 = 0
		System.Int32 length = multipliers.Length

		while (local3 < length)
		    RootMotion.FinalIK.InteractionTarget/Multiplier multiplier = multipliers[local3]

		    if (multiplier.curve != curveType)
		        local3 += 1
		    endwhile
            
		    goto INSN_18387491F
            
		    System.Single multiplier2 = multiplier.multiplier
		    return multiplier2

		    INSN_18387491F:
		    return constant4
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void ResetRotation()
		UnityEngine.Transform pivot = this.pivot
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(pivot, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform pivot2 = this.pivot
		    UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		    pivot2.localRotation = defaultLocalRotation
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void RotateTo(UnityEngine.Vector3 position)
		ulong local2 = 0
		UnityEngine.Transform pivot = this.pivot
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(pivot, local5) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform pivot2 = this.pivot
		    UnityEngine.Transform lastPivot = this.lastPivot

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(pivot2, lastPivot) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Transform pivot3 = this.pivot

		        UnityEngine.Quaternion localRotation = pivot2.localRotation
		        UnityEngine.Transform pivot4 = this.pivot
		        this.lastPivot = pivot4
		        this.defaultLocalRotation = constant19
		    endif
            
		    UnityEngine.Transform pivot5 = this.pivot

		    pivot5.set_localRotation()
		    System.Single twistWeight = this.twistWeight
		    ulong local19 = 0
		    ulong local20 = 0

		    if (twistWeight <= local19)
                goto INSN_183874FBD
            endif

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Vector3 position = this.position
		    UnityEngine.Transform pivot6 = this.pivot

		    UnityEngine.Vector3 position2 = this.position
		    UnityEngine.Transform pivot7 = this.pivot

		    UnityEngine.Quaternion rotation = this.rotation
		    System.Single single = this.twistAxis.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    [instruction error - managed method being called is null]
		    UnityEngine.Transform pivot8 = this.pivot

		    UnityEngine.Vector3 position3 = single.position

		    [instruction error - managed method being called is null]

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    UnityEngine.Quaternion.Internal_ToAxisAngleRad()
		    System.Single local51 =  * 57.29578
		      =  * .
		      =  * .
		      =  * .

		    if (local19 <= constant24)
                goto INSN_183874F0E
            endif

		    INSN_183874F0E:

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()
		    UnityEngine.Transform pivot9 = this.pivot

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()
		    UnityEngine.Transform pivot10 = this.pivot

		    UnityEngine.Quaternion rotation2 = single.rotation

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		    pivot9.set_rotation()

		    INSN_183874FBD:
		    System.Single swingWeight = this.swingWeight

		    if (swingWeight <= local19)
                goto INSN_183875179
            endif

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Vector3 position4 = this.position
		    UnityEngine.Transform pivot11 = this.pivot

		    UnityEngine.Vector3 position5 = this.position
		    local51 = local57
		    UnityEngine.Transform pivot12 = this.pivot

		    UnityEngine.Vector3 position6 = this.position
		    local57 = swingWeight
		    swingWeight = local51
		    local51 = local57

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.FromToRotation()
		    UnityEngine.Transform pivot13 = this.pivot

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Lerp()
		    UnityEngine.Transform pivot14 = this.pivot

		    UnityEngine.Quaternion rotation3 = this.rotation

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		    pivot13.set_rotation()

		    INSN_183875179:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTarget
	System.Void .ctor()
		this.interactionSpeedMlp = 1

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		this.twistAxis.z = single
		this.twistWeight = 1
		this.rotateOnce = True

		base..ctor()
		return


