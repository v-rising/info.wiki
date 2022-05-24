Type: RootMotion.BipedNaming:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.BipedNaming/BoneType
		RootMotion.BipedNaming/BoneSide

	Static Field: typeLeft
		Type: System.String[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: typeRight
		Type: System.String[]
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: typeSpine
		Type: System.String[]
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: typeHead
		Type: System.String[]
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: typeArm
		Type: System.String[]
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: typeLeg
		Type: System.String[]
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: typeTail
		Type: System.String[]
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: typeEye
		Type: System.String[]
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: typeExclude
		Type: System.String[]
		Offset in Defining Type: 0x40
		Has Default: False

	Static Field: typeExcludeSpine
		Type: System.String[]
		Offset in Defining Type: 0x48
		Has Default: False

	Static Field: typeExcludeHead
		Type: System.String[]
		Offset in Defining Type: 0x50
		Has Default: False

	Static Field: typeExcludeArm
		Type: System.String[]
		Offset in Defining Type: 0x58
		Has Default: False

	Static Field: typeExcludeLeg
		Type: System.String[]
		Offset in Defining Type: 0x60
		Has Default: False

	Static Field: typeExcludeTail
		Type: System.String[]
		Offset in Defining Type: 0x68
		Has Default: False

	Static Field: typeExcludeEye
		Type: System.String[]
		Offset in Defining Type: 0x70
		Has Default: False

	Static Field: pelvis
		Type: System.String[]
		Offset in Defining Type: 0x78
		Has Default: False

	Static Field: hand
		Type: System.String[]
		Offset in Defining Type: 0x80
		Has Default: False

	Static Field: foot
		Type: System.String[]
		Offset in Defining Type: 0x88
		Has Default: False

	Method: GetBonesOfType:
		Accessibility: Public
		Return Type: UnityEngine.Transform[]
		File Offset 0x03A40850
		Ram Offset 0x183a41450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneType
			Type: RootMotion.BipedNaming/BoneType
			Default Value: 
		Parameter 1:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetBonesOfSide:
		Accessibility: Public
		Return Type: UnityEngine.Transform[]
		File Offset 0x03A404E0
		Ram Offset 0x183a410e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneSide
			Type: RootMotion.BipedNaming/BoneSide
			Default Value: 
		Parameter 1:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetBonesOfTypeAndSide:
		Accessibility: Public
		Return Type: UnityEngine.Transform[]
		File Offset 0x03A40670
		Ram Offset 0x183a41270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneType
			Type: RootMotion.BipedNaming/BoneType
			Default Value: 
		Parameter 1:
			Name: boneSide
			Type: RootMotion.BipedNaming/BoneSide
			Default Value: 
		Parameter 2:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetFirstBoneOfTypeAndSide:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03A409E0
		Ram Offset 0x183a415e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneType
			Type: RootMotion.BipedNaming/BoneType
			Default Value: 
		Parameter 1:
			Name: boneSide
			Type: RootMotion.BipedNaming/BoneSide
			Default Value: 
		Parameter 2:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetNamingMatch:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03A40A90
		Ram Offset 0x183a41690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: namings
			Type: System.String[][]
			Default Value: 
	Method: GetBoneType:
		Accessibility: Public
		Return Type: RootMotion.BipedNaming/BoneType
		File Offset 0x03A3FF30
		Ram Offset 0x183a40b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: GetBoneSide:
		Accessibility: Public
		Return Type: RootMotion.BipedNaming/BoneSide
		File Offset 0x03A3FBE0
		Ram Offset 0x183a407e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: GetBone:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03A40450
		Ram Offset 0x183a41050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: boneType
			Type: RootMotion.BipedNaming/BoneType
			Default Value: 
		Parameter 2:
			Name: boneSide
			Type: RootMotion.BipedNaming/BoneSide
			Default Value: 0
		Parameter 3:
			Name: namings
			Type: System.String[][]
			Default Value: 
	Method: isLeft:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44820
		Ram Offset 0x183a45420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isRight:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44A50
		Ram Offset 0x183a45650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isSpine:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44BC0
		Ram Offset 0x183a457c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isHead:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44760
		Ram Offset 0x183a45360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isArm:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A445E0
		Ram Offset 0x183a451e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isLeg:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44990
		Ram Offset 0x183a45590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isTail:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44C80
		Ram Offset 0x183a45880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isEye:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A446A0
		Ram Offset 0x183a452a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isTypeExclude:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44D40
		Ram Offset 0x183a45940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: matchesNaming:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44ED0
		Ram Offset 0x183a45ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namingConvention
			Type: System.String[]
			Default Value: 
	Method: excludesNaming:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A444F0
		Ram Offset 0x183a450f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namingConvention
			Type: System.String[]
			Default Value: 
	Method: matchesLastLetter:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A44E10
		Ram Offset 0x183a45a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: namingConvention
			Type: System.String[]
			Default Value: 
	Method: LastLetterIs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03A40BC0
		Ram Offset 0x183a417c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: letter
			Type: System.String
			Default Value: 
	Method: firstLetter:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03A44580
		Ram Offset 0x183a45180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: lastLetter:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03A44DB0
		Ram Offset 0x183a459b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A40C00
		Ram Offset 0x183a41800
		Virtual Method Slot: 65535
