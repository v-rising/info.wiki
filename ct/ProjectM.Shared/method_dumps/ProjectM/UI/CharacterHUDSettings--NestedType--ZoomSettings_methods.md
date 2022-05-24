Type: ZoomSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDSettings/ZoomSettings
	System.Single Evaluate(System.Single normalizedZoom)
		UnityEngine.AnimationCurve curve = this.Curve

		System.Single single = curve.Evaluate(normalizedZoom) //(Single time)
		return single
		throw new System.NullReferenceException()


