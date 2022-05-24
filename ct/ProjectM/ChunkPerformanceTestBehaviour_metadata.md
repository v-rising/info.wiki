Type: ChunkPerformanceTestBehaviour:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ChunkPerformanceTestBehaviour/TestSettings
		ChunkPerformanceTestBehaviour/ChunkData
		ChunkPerformanceTestBehaviour/SampleData
		ChunkPerformanceTestBehaviour/TestPhase

	Static Field: ChunkSizeX
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 320

	Field: ComputeShader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurrentTestData
		Type: ChunkPerformanceTestBehaviour/TestSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CurrentTestPhase
		Type: ChunkPerformanceTestBehaviour/TestPhase
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ChunkSampleData
		Type: System.Collections.Generic.List`1<ChunkPerformanceTestBehaviour/ChunkData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurrentChunk
		Type: ChunkPerformanceTestBehaviour/ChunkData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CurrentSample
		Type: ChunkPerformanceTestBehaviour/SampleData
		Offset in Defining Type: 0x40
		Has Default: False

	Field: StartTilePosition
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: CurrentTilePosition
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x64
		Has Default: False

	Field: IterationsXY
		Type: UnityEngine.Vector2Int
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: TimeSinceLastSample
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: NumTestChunks
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ChunksTested
		Type: System.Int32
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: SamplesTaken
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TestEnd
		Type: System.Boolean
		Offset in Defining Type: 0x84
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E5330
		Ram Offset 0x1823e6530
		Virtual Method Slot: 65535

	Method: SetTestDataAndStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E52B0
		Ram Offset 0x1823e64b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ChunkPerformanceTestBehaviour/TestSettings
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E5420
		Ram Offset 0x1823e6620
		Virtual Method Slot: 65535

	Method: CalculateNextTeleportPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E5180
		Ram Offset 0x1823e6380
		Virtual Method Slot: 65535

	Method: ExportTestResults:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023E51D0
		Ram Offset 0x1823e63d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023E5950
		Ram Offset 0x1823e6b50
		Virtual Method Slot: 65535
