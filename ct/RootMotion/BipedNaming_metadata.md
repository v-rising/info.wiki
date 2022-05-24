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
		File Offset 0x0516D910
		Ram Offset 0x18516eb10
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
		File Offset 0x0516D5A0
		Ram Offset 0x18516e7a0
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
		File Offset 0x0516D730
		Ram Offset 0x18516e930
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
		File Offset 0x0516DAA0
		Ram Offset 0x18516eca0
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
		File Offset 0x0516DB50
		Ram Offset 0x18516ed50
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
		File Offset 0x0516CFF0
		Ram Offset 0x18516e1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: GetBoneSide:
		Accessibility: Public
		Return Type: RootMotion.BipedNaming/BoneSide
		File Offset 0x0516CCA0
		Ram Offset 0x18516dea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: GetBone:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0516D510
		Ram Offset 0x18516e710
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
		File Offset 0x051718E0
		Ram Offset 0x185172ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isRight:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171B10
		Ram Offset 0x185172d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isSpine:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171C80
		Ram Offset 0x185172e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isHead:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171820
		Ram Offset 0x185172a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isArm:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x051716A0
		Ram Offset 0x1851728a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isLeg:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171A50
		Ram Offset 0x185172c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isTail:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171D40
		Ram Offset 0x185172f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isEye:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171760
		Ram Offset 0x185172960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: isTypeExclude:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171E00
		Ram Offset 0x185173000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: matchesNaming:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05171F90
		Ram Offset 0x185173190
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
		File Offset 0x051715B0
		Ram Offset 0x1851727b0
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
		File Offset 0x05171ED0
		Ram Offset 0x1851730d0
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
		File Offset 0x0516DC80
		Ram Offset 0x18516ee80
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
		File Offset 0x05171640
		Ram Offset 0x185172840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: lastLetter:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x05171E70
		Ram Offset 0x185173070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneName
			Type: System.String
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0516DCC0
		Ram Offset 0x18516eec0
		Virtual Method Slot: 65535
