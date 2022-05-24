Type: InteractionTrigger


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page10.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_interaction_trigger.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void OpenTutorial4()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=-TDZpNjt2mk&index=15&list=PLVxSIA1OaTOu8Nos3CalXbJ2DrKnntMv6") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Int32 GetBestRangeIndex(UnityEngine.Transform character, UnityEngine.Transform raycastFrom, UnityEngine.RaycastHit raycastHit)
		ulong local4 = 0

		UnityEngine.Collider component = base.GetComponent<UnityEngine.Collider>()
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local7) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.InteractionTrigger/Range[] ranges = this.ranges
		    ulong local10 = 0

		    while (local10 < ranges.Length)
		        RootMotion.FinalIK.InteractionTrigger/Range range = ranges[local10]

		        UnityEngine.Transform transform = base.transform
		        System.Int32 m_Collider = raycastHit.m_Collider
		        System.Single single = raycastHit.m_Normal.y

		        System.Boolean isInRange = range.IsInRange()

		        if (isInRange != False)
		        endif
                
		        RootMotion.FinalIK.InteractionTrigger/Range[] ranges2 = this.ranges
		        local10 += 1
		    endwhile
            
		    return -1
		endif
        

		UnityEngine.Transform transform2 = base.transform
		ulong local23 = 0

		RootMotion.Warning.Log("Using the InteractionTrigger requires a Collider component.", transform2, local23) //(String message, Transform context, Boolean logInEditMode)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.FinalIK.InteractionTrigger/Range[] local2 = new RootMotion.FinalIK.InteractionTrigger/Range[local1]
		this.ranges = local2

		base..ctor()
		return


