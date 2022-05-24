Type: ProjectM.ClaimedAchievementsEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.ClaimedAchievementsEvent/<Data>e__FixedBuffer

	Static Field: MAX_ACHIEVEMENTS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Field: DataLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MAX_DATA_LENGTH_BYTES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1028

	Field: Data
		Type: ProjectM.ClaimedAchievementsEvent/<Data>e__FixedBuffer
		Offset in Defining Type: 0x4
		Has Default: False

	Method: CreateEvent:
		Accessibility: Public
		Return Type: ProjectM.ClaimedAchievementsEvent
		File Offset 0x023E9C10
		Ram Offset 0x1823eae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: claimedAchievements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement>
			Default Value: 
	Method: ReadEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EA0A0
		Ram Offset 0x1823eb2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: claimedAchievementsEvent
			Type: ProjectM.ClaimedAchievementsEvent
			Default Value: 
		Parameter 1:
			Name: claimedAchievements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement>
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EA230
		Ram Offset 0x1823eb430
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023EA030
		Ram Offset 0x1823eb230
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 