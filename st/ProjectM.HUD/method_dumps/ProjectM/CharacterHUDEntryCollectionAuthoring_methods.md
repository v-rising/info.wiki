Type: CharacterHUDEntryCollectionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterHUDEntryCollectionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.CharacterHUDEntryCollection characterHUDEntryCollection = new ProjectM.CharacterHUDEntryCollection()

		characterHUDEntryCollection..ctor()
		ProjectM.UI.CharacterHUDEntry baseUnitEntry = this.BaseUnitEntry

		UnityEngine.GameObject gameObject = baseUnitEntry.gameObject
		characterHUDEntryCollection.BaseUnitEntry = gameObject
		ProjectM.UI.CharacterHUDEntry baseUnitNamedEntry = this.BaseUnitNamedEntry

		UnityEngine.GameObject gameObject2 = baseUnitNamedEntry.gameObject
		characterHUDEntryCollection.BaseUnitNamedEntry = gameObject2
		ProjectM.UI.CharacterHUDEntry baseUnitShortEntry = this.BaseUnitShortEntry

		UnityEngine.GameObject gameObject3 = baseUnitShortEntry.gameObject
		characterHUDEntryCollection.BaseUnitShortEntry = gameObject3
		ProjectM.UI.CharacterHUDEntry bloodTypeEntry = this.BloodTypeEntry

		UnityEngine.GameObject gameObject4 = bloodTypeEntry.gameObject
		characterHUDEntryCollection.BloodTypeEntry = gameObject4
		ProjectM.UI.CharacterHUDEntry bossUnitEntry = this.BossUnitEntry

		UnityEngine.GameObject gameObject5 = bossUnitEntry.gameObject
		characterHUDEntryCollection.BossUnitEntry = gameObject5
		ProjectM.UI.CharacterHUDEntry characterEntry = this.CharacterEntry

		UnityEngine.GameObject gameObject6 = characterEntry.gameObject
		characterHUDEntryCollection.CharacterEntry = gameObject6
		ProjectM.UI.CharacterHUDEntry eliteUnitEntry = this.EliteUnitEntry

		UnityEngine.GameObject gameObject7 = eliteUnitEntry.gameObject
		characterHUDEntryCollection.EliteUnitEntry = gameObject7
		ProjectM.UI.CharacterHUDEntry eliteUnitNamedEntry = this.EliteUnitNamedEntry

		UnityEngine.GameObject gameObject8 = eliteUnitNamedEntry.gameObject
		characterHUDEntryCollection.EliteUnitNamedEntry = gameObject8
		ProjectM.UI.CharacterHUDEntry vampireHunterEntry = this.VampireHunterEntry

		UnityEngine.GameObject gameObject9 = vampireHunterEntry.gameObject
		characterHUDEntryCollection.VampireHunterEntry = gameObject9
		ProjectM.UI.CharacterHUDEntry baseUnitTraderEntry = this.BaseUnitTraderEntry

		UnityEngine.GameObject gameObject10 = baseUnitTraderEntry.gameObject
		characterHUDEntryCollection.BaseUnitTraderEntry = gameObject10
		ProjectM.UI.CharacterHUDEntry siegeUnitEntry = this.SiegeUnitEntry

		UnityEngine.GameObject gameObject11 = siegeUnitEntry.gameObject
		characterHUDEntryCollection.SiegeUnitEntry = gameObject11

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.CharacterHUDEntryCollection>(dstManager, entity, characterHUDEntryCollection) //(EntityManager manager, Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterHUDEntryCollectionAuthoring
	System.Void .ctor()

		base..ctor()
		return


