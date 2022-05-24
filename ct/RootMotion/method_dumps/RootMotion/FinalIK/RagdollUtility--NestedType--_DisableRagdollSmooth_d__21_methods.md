Type: <DisableRagdollSmooth>d__21


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ulong local2 = 0
		RootMotion.FinalIK.RagdollUtility <>4__this = this.<>4__this

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state != 1)
                    goto INSN_185E62D80
                endif
		        this.<>1__state = 4294967295
		    else
		        this.<>1__state = 4294967295
		    else
		        this.<>1__state = 4294967295
		        RootMotion.FinalIK.RagdollUtility/Rigidbone[] rigidbones = <>4__this.rigidbones
		        System.Int32 length = rigidbones.Length

		        if (local2 < length)
		            RootMotion.FinalIK.RagdollUtility/Rigidbone rigidbone = rigidbones[local2]
		            UnityEngine.Rigidbody rigidbody = rigidbone.r
		            System.Int64 local10 = 1

		            rigidbody.isKinematic = local10
		            local2 += 1
		        endif
                
		        RootMotion.FinalIK.IK[] allIKComponents = <>4__this.allIKComponents
		        System.Int32 length2 = allIKComponents.Length

		        if (local2 >= length2)
                    goto INSN_185E62D00
                endif
		        System.Boolean[] fixTransforms = <>4__this.fixTransforms
		        RootMotion.FinalIK.IK iK = allIKComponents[local2]
		        System.Boolean local15 =  != local2
		        iK.fixTransforms = local15
		        System.Boolean[] disabledIKComponents = <>4__this.disabledIKComponents

		        if ( == local2)
                    goto INSN_185E62CF7
                endif
		        RootMotion.FinalIK.IK[] allIKComponents2 = <>4__this.allIKComponents
		        RootMotion.FinalIK.IK iK2 = allIKComponents2[local2]
		        System.Int64 local20 = 1

		        iK2.enabled = local20

		        INSN_185E62CF7:
		        local2 += 1

		        INSN_185E62D00:
		        UnityEngine.Animator animator = <>4__this.animator
		        UnityEngine.AnimatorUpdateMode animatorUpdateMode = <>4__this.animatorUpdateMode

		        animator.updateMode = animatorUpdateMode
		        UnityEngine.Animator animator2 = <>4__this.animator
		        System.Int64 local26 = 1

		        animator2.enabled = local26
		    endif
            
		    System.Single ragdollWeight = <>4__this.ragdollWeight
		    ulong local28 = 0

		    if (ragdollWeight <= local28)
                goto INSN_185E62D95
            endif

		    System.Single single = UnityEngine.Mathf.SmoothDamp()
		    <>4__this.ragdollWeight = single
		    <>4__this.ragdollWeight = local2
		    this.<>2__current = local2
		    this.<>1__state = 1
		    System.Int64 local32 = 1
		endif
        
		return local32

		INSN_185E62D95:
		this.<>2__current = 0
		. = 2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


