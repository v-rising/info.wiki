Type: ProjectM.Audio.StudioEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Event
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StopMode
		Type: ProjectM.Audio.StudioEventStopModeEnum
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SourcePrefabGuidPlayedFrom
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Pitch
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Volume
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinDistance
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxDistance
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x30
		Has Default: False
