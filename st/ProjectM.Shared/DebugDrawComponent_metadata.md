Type: ProjectM.StunDebug.DebugDrawComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: _ActiveTags
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ExistingTags
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Widgets
		Type: System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RemoveList
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ModelDrawer
		Type: ProjectM.StunDebug.ModelDrawer
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HudDrawer
		Type: ProjectM.StunDebug.HudDrawer
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ShowAllTags
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Active
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: TimeoutDuration
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: GetWidget:
		Accessibility: Public
		Return Type: ProjectM.StunDebug.DebugWidget
		File Offset 0x013D22A0
		Ram Offset 0x1813d2ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: SetTagActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D2920
		Ram Offset 0x1813d3520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: GetTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: GetActiveTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: RegisterTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D28A0
		Ram Offset 0x1813d34a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: IsTagActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013D2350
		Ram Offset 0x1813d2f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: AddWidget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013D1CD0
		Ram Offset 0x1813d28d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: widget
			Type: ProjectM.StunDebug.DebugWidget
			Default Value: 
	Method: OnGUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013D25D0
		Ram Offset 0x1813d31d0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013D2430
		Ram Offset 0x1813d3030
		Virtual Method Slot: 65535

	Method: OnPostRender:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013D2880
		Ram Offset 0x1813d3480
		Virtual Method Slot: 65535

	Method: CheckInactiveWidgets:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x013D1D90
		Ram Offset 0x1813d2990
		Virtual Method Slot: 65535

	Method: IsWidgetActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013D23D0
		Ram Offset 0x1813d2fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: DrawSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D2100
		Ram Offset 0x1813d2d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawCube:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D2090
		Ram Offset 0x1813d2c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: scale
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D2210
		Ram Offset 0x1813d2e10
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
		File Offset 0x013D2150
		Ram Offset 0x1813d2d50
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
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D29E0
		Ram Offset 0x1813d35e0
		Virtual Method Slot: 65535
