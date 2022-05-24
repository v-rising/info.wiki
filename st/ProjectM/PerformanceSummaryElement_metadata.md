Type: ProjectM.PerformanceSummaryElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: FrameTime
		Type: ProjectM.PerformanceSummary_FloatAggregates
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ClientFps
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ServerFps
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NetworkLatency
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NetworkBytesSentPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x40
		Has Default: False

	Field: NetworkBytesReceivedPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x50
		Has Default: False

	Field: NetworkPacketsSentPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x60
		Has Default: False

	Field: NetworkPacketsReceivedPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x70
		Has Default: False

	Field: NetworkMessagesSentPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x80
		Has Default: False

	Field: NetworkMessagesReceivedPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0x90
		Has Default: False

	Field: NetworkMessagesMaxBytesSentPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: NetworkMessagesMaxBytesReceivedPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Positions
		Type: ProjectM.PerformanceSummary_Positions
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: SoundCpuPerSecond
		Type: ProjectM.PerformanceSummary_FloatAggregates
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: SoundMemoryPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: HybridModelCountPerSecond
		Type: ProjectM.PerformanceSummary_IntAggregates
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: HourOfDay
		Type: System.Int32
		Offset in Defining Type: 0x108
		Has Default: False

	Field: Memory
		Type: System.Int32
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: ClientEnabledEntities
		Type: System.Int32
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ClientDisabledEntities
		Type: System.Int32
		Offset in Defining Type: 0x114
		Has Default: False

	Field: ServerEnabledEntities
		Type: System.Int32
		Offset in Defining Type: 0x118
		Has Default: False

	Field: ServerDisabledEntities
		Type: System.Int32
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: ArchetypeCount
		Type: System.Int32
		Offset in Defining Type: 0x120
		Has Default: False

	Field: ElapsedTime
		Type: System.Single
		Offset in Defining Type: 0x124
		Has Default: False

	Field: Time
		Type: System.DateTime
		Offset in Defining Type: 0x128
		Has Default: False

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6C990
		Ram Offset 0x184b6d590
		Virtual Method Slot: 3

	Method: GetCsvHeader:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6B320
		Ram Offset 0x184b6bf20
		Virtual Method Slot: 65535

	Method: ToCsvRow:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6BC30
		Ram Offset 0x184b6c830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkMetadatas
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetChunkName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04B6B1C0
		Ram Offset 0x184b6bdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: chunkMetadatas
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: CsvAppend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B6B150
		Ram Offset 0x184b6bd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: builder
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: s
			Type: System.String
			Default Value: 