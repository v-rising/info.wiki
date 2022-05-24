Type: ProjectM.Experience:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.Experience/BREAK_TYPE

	Field: Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxLevel
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UnlockedWisdomPoints
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpentProgressionPoints
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ShowHighlight
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LevelUpSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ProgrssoionLevelToEntityLevelCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitLevelDiffXPFactorCurve_HigherLevel
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UnitLevelDiffXPFactorCurve_LowerLevel
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RequiredXPForLevelCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TotalExperienceForMax
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaxProgressionLevel
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: GetAvailableProgressionPointsAtLevel:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0225A510
		Ram Offset 0x18225b710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 
	Method: GetExperienceAndLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225A800
		Ram Offset 0x18225ba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minXp
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxXp
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: curveLookup
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: SetLevel:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225A950
		Ram Offset 0x18225bb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setLevel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: curveLookup
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GetExperienceForLevel:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0225A8C0
		Ram Offset 0x18225bac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getLevel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: curveLookup
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GetExperienceAndLevel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0225A720
		Ram Offset 0x18225b920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: minXp
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: maxXp
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: returnType
			Type: ProjectM.Experience/BREAK_TYPE
			Default Value: 
		Parameter 5:
			Name: curveLookup
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GetExpToNextLevel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0225A5E0
		Ram Offset 0x18225b7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: curveLookup
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GainExperience:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exp
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: xpSourceLevel
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: networkedSequence
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 5:
			Name: getRotation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation>
			Default Value: 
		Parameter 6:
			Name: user
			Type: ProjectM.Network.User
			Default Value: 
		Parameter 7:
			Name: debugProgression
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 