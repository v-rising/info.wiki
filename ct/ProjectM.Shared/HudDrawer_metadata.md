Type: ProjectM.StunDebug.HudDrawer:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.StunDebug.HudDrawer/ViewSpace
		ProjectM.StunDebug.HudDrawer/StringData
		ProjectM.StunDebug.HudDrawer/FreeText
		ProjectM.StunDebug.HudDrawer/UsedText
		ProjectM.StunDebug.HudDrawer/OneShotString

	Field: _Canvas
		Type: UnityEngine.Canvas
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _StringsToDraw
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StringsThatDidntFoundOld
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TextPool
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/FreeText>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UsedTexts
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/UsedText>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _OneShotStrings
		Type: System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/OneShotString>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C5A70
		Ram Offset 0x1833c6c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
	Method: ActivateAndSetData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C53B0
		Ram Offset 0x1833c65b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textComponent
			Type: UnityEngine.UI.Text
			Default Value: 
		Parameter 1:
			Name: stringData
			Type: ProjectM.StunDebug.HudDrawer/StringData
			Default Value: 
	Method: ReturnToPool:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C59A0
		Ram Offset 0x1833c6ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textComponent
			Type: UnityEngine.UI.Text
			Default Value: 
	Method: AllocateNewText:
		Accessibility: Private
		Return Type: UnityEngine.UI.Text
		File Offset 0x033C54D0
		Ram Offset 0x1833c66d0
		Virtual Method Slot: 65535

	Method: DrawString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C5810
		Ram Offset 0x1833c6a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 3:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 
		Parameter 4:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 5:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawStringOneShot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C5690
		Ram Offset 0x1833c6890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: velocity
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 
		Parameter 6:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 7:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C6E80
		Ram Offset 0x1833c8080
		Virtual Method Slot: 65535
