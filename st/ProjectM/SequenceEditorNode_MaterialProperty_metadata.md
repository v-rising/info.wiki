Type: ProjectM.Sequencer.SequenceEditorNode_MaterialProperty:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode_WithDuration

	Interfaces:

	Field: _ParameterName
		Type: System.String
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CustomPropertyName
		Type: System.String
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _UseCustomProperty
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _Property
		Type: ProjectM.Sequencer.SupportedDotsProperty
		Offset in Defining Type: 0x94
		Has Default: False

	Field: _RendererTagMask
		Type: ProjectM.RendererTagMask
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Importance
		Type: System.Int32
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _MaterialPropertyType
		Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: _FloatValue
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _Float4Value
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Target
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA7A0
		Ram Offset 0x1800cb3a0
		Virtual Method Slot: 4

	Method: get_MaterialPropertyType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
		File Offset 0x019F5270
		Ram Offset 0x1819f5e70
		Virtual Method Slot: 65535

	Method: set_MaterialPropertyType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020A5E30
		Ram Offset 0x1820a6a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
			Default Value: 
	Method: get_FloatValue:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0446EB80
		Ram Offset 0x18446f780
		Virtual Method Slot: 65535

	Method: set_FloatValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446EC00
		Ram Offset 0x18446f800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Float4Value:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5870
		Ram Offset 0x184cb6470
		Virtual Method Slot: 65535

	Method: set_Float4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB58D0
		Ram Offset 0x184cb64d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB5890
		Ram Offset 0x184cb6490
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB58F0
		Ram Offset 0x184cb64f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_UseCustomProperty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A821E0
		Ram Offset 0x181a82de0
		Virtual Method Slot: 65535

	Method: set_UseCustomProperty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A822B0
		Ram Offset 0x181a82eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CustomPropertyName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: set_CustomPropertyName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED6CC0
		Ram Offset 0x180ed78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Property:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SupportedDotsProperty
		File Offset 0x0285AD10
		Ram Offset 0x18285b910
		Virtual Method Slot: 65535

	Method: set_Property:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB86C0
		Ram Offset 0x184cb92c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SupportedDotsProperty
			Default Value: 
	Method: get_RendererTagMask:
		Accessibility: Public
		Return Type: ProjectM.RendererTagMask
		File Offset 0x00D9C6B0
		Ram Offset 0x180d9d2b0
		Virtual Method Slot: 65535

	Method: set_RendererTagMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018E0790
		Ram Offset 0x1818e1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.RendererTagMask
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB8680
		Ram Offset 0x184cb9280
		Virtual Method Slot: 6

	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019F5260
		Ram Offset 0x1819f5e60
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB86B0
		Ram Offset 0x184cb92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB52E0
		Ram Offset 0x184cb5ee0
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB8590
		Ram Offset 0x184cb9190
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB8630
		Ram Offset 0x184cb9230
		Virtual Method Slot: 65535
