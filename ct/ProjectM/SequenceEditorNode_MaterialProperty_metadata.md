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
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 4

	Method: get_MaterialPropertyType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
		File Offset 0x00C88AA0
		Ram Offset 0x180c89ca0
		Virtual Method Slot: 65535

	Method: set_MaterialPropertyType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFE0
		Ram Offset 0x18365d1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.MaterialPropertyTypeEnum
			Default Value: 
	Method: get_FloatValue:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365BF60
		Ram Offset 0x18365d160
		Virtual Method Slot: 65535

	Method: set_FloatValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFB0
		Ram Offset 0x18365d1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Float4Value:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03659130
		Ram Offset 0x18365a330
		Virtual Method Slot: 65535

	Method: set_Float4Value:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659190
		Ram Offset 0x18365a390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_Target:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x03659150
		Ram Offset 0x18365a350
		Virtual Method Slot: 65535

	Method: set_Target:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036591B0
		Ram Offset 0x18365a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_UseCustomProperty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D11EA0
		Ram Offset 0x180d130a0
		Virtual Method Slot: 65535

	Method: set_UseCustomProperty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D11EC0
		Ram Offset 0x180d130c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_CustomPropertyName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: set_CustomPropertyName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Property:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SupportedDotsProperty
		File Offset 0x01182DB0
		Ram Offset 0x181183fb0
		Virtual Method Slot: 65535

	Method: set_Property:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFF0
		Ram Offset 0x18365d1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SupportedDotsProperty
			Default Value: 
	Method: get_RendererTagMask:
		Accessibility: Public
		Return Type: ProjectM.RendererTagMask
		File Offset 0x00C82BF0
		Ram Offset 0x180c83df0
		Virtual Method Slot: 65535

	Method: set_RendererTagMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C50
		Ram Offset 0x180c83e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.RendererTagMask
			Default Value: 
	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365BF80
		Ram Offset 0x18365d180
		Virtual Method Slot: 6

	Method: get_Importance:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C88A90
		Ram Offset 0x180c89c90
		Virtual Method Slot: 65535

	Method: set_Importance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365BFD0
		Ram Offset 0x18365d1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03658BA0
		Ram Offset 0x183659da0
		Virtual Method Slot: 8

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365BE70
		Ram Offset 0x18365d070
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
		File Offset 0x0365BF10
		Ram Offset 0x18365d110
		Virtual Method Slot: 65535
