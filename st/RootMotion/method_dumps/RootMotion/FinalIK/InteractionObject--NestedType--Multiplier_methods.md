Type: Multiplier


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/Multiplier
	System.Single GetValue(RootMotion.FinalIK.InteractionObject/WeightCurve weightCurve, System.Single timer)
		UnityEngine.AnimationCurve curve = weightCurve.curve

		System.Single single = curve.Evaluate(timer) //(Single time)
		System.Single local6 = single * this.multiplier
		return local6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.InteractionObject/Multiplier
	System.Void .ctor()
		this.multiplier = 1

		base..ctor()
		return


