Type: TrackPositionDeltaComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.TrackPositionDeltaComponent
	System.Void Start()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this._LastPos.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.TrackPositionDeltaComponent
	System.Void Update()
		ulong local1 = 0
		System.Single single = this._LastPos.z

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z

		System.Single magnitude = .magnitude

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single3 = position2.z
		this._LastPos.z = single3

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat(name, " deltaMovement") //(String str0, String str1)

		ProjectM.StunDebug.StunDebug.TrackValue(string, magnitude) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.TrackPositionDeltaComponent
	System.Void .ctor()

		base..ctor()
		return


