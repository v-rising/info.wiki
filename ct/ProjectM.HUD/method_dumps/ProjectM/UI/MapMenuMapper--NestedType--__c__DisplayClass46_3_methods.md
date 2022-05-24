Type: <>c__DisplayClass46_3


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_3
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_3
	System.Void <OnUpdate>b__11()
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 cS$<>8__locals3 = this.CS$<>8__locals3
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = cS$<>8__locals3.CS$<>8__locals2
		ProjectM.UI.MapMenuMapper <>4__this = cS$<>8__locals2.<>4__this
		System.Int32 spawnLocationIndex = this.entry.SpawnLocationIndex
		ProjectM.Network.NetworkId spawnLocationIcon = this.entry.SpawnLocationIcon
		ProjectM.SpawnLocationSelector spawnLocationSelector = this.entry.SpawnLocationSelector
		System.Boolean localPlayerExists = cS$<>8__locals2.localPlayerExists

		<>4__this.SendSpawnEvent(localPlayerExists, spawnLocationSelector, spawnLocationIcon, spawnLocationIndex) //(Boolean respawn, SpawnLocationSelector spawnLocationSelector, NetworkId spawnLocationIcon, Int32 spawnLocationIndex)
		return
		throw new System.NullReferenceException()


