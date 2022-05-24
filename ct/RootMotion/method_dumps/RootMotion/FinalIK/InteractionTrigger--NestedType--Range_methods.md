Type: Range


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/Range
	System.Boolean IsInRange(UnityEngine.Transform character, UnityEngine.Transform raycastFrom, UnityEngine.RaycastHit raycastHit, UnityEngine.Transform trigger, System.Single& maxError)
		RootMotion.FinalIK.InteractionTrigger/CharacterPosition characterPosition = this.characterPosition
		. = 0
		. = 0
		. = 0

		System.Boolean isInRange = characterPosition.IsInRange()

		if (isInRange != False)
		    RootMotion.FinalIK.InteractionTrigger/CameraPosition cameraPosition = this.cameraPosition
		    System.Int32 m_Collider = raycastHit.m_Collider
		    System.Single single = raycastHit.m_Normal.y

		    System.Boolean isInRange2 = cameraPosition.IsInRange()

		    if (isInRange2 != False)

		        System.Single single2 = UnityEngine.Mathf.Max()
		        return True
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionTrigger/Range
	System.Void .ctor()
		this.show = True

		base..ctor()
		return


