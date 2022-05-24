Type: SpineEffector


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK/SpineEffector
	System.Void .ctor()
		this.horizontalWeight = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GrounderFBBIK/SpineEffector
	System.Void .ctor(RootMotion.FinalIK.FullBodyBipedEffector effectorType, System.Single horizontalWeight, System.Single verticalWeight)
		System.Int32 local4 = effectorType.value__
		this.horizontalWeight = 1

		base..ctor()
		this.horizontalWeight = horizontalWeight
		this.verticalWeight = verticalWeight
		this.effectorType = local4
		return


