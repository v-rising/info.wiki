Type: <>c__DisplayClass39_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass39_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass39_0
	System.Void <HandleInput>b__0()
		ProjectM.UI.MapMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		ProjectM.UI.MapMenuMapper <>4__this2 = this.<>4__this
		System.Byte zoneIndex = zoneId.ZoneIndex
		Unity.Entities.Entity _Target = <>4__this2._Target

		ProjectM.Network.NetworkId component = <>4__this2.GetComponent<ProjectM.Network.NetworkId>(_Target) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.AbortMissionEvent>()
		return
		throw new System.NullReferenceException()


