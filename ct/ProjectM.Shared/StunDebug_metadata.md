Type: ProjectM.StunDebug.StunDebug:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _DrawComponent
		Type: ProjectM.StunDebug.DebugDrawComponent
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _Camera
		Type: UnityEngine.Camera
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _Tracker
		Type: ProjectM.StunDebug.Tracker
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _Active
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BFD80
		Ram Offset 0x1822c0f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BFC80
		Ram Offset 0x1822c0e80
		Virtual Method Slot: 65535

	Method: set_ShowAllTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BFE70
		Ram Offset 0x1822c1070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ShowAllTags:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BFCE0
		Ram Offset 0x1822c0ee0
		Virtual Method Slot: 65535

	Method: SetTagActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BF510
		Ram Offset 0x1822c0710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: IsTagActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022BF3A0
		Ram Offset 0x1822c05a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: GetTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x022BF1D0
		Ram Offset 0x1822c03d0
		Virtual Method Slot: 65535

	Method: GetActiveTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x022BED40
		Ram Offset 0x1822bff40
		Virtual Method Slot: 65535

	Method: RegisterTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BF460
		Ram Offset 0x1822c0660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: GetDebugDrawComponent:
		Accessibility: Private
		Return Type: ProjectM.StunDebug.DebugDrawComponent
		File Offset 0x022BEE00
		Ram Offset 0x1822c0000
		Virtual Method Slot: 65535

	Method: GetTracker:
		Accessibility: Private
		Return Type: ProjectM.StunDebug.Tracker
		File Offset 0x022BF290
		Ram Offset 0x1822c0490
		Virtual Method Slot: 65535

	Method: GetRandomColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x022BF0E0
		Ram Offset 0x1822c02e0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BFB30
		Ram Offset 0x1822c0d30
		Virtual Method Slot: 65535

	Method: TrackValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BF8E0
		Ram Offset 0x1822c0ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: TrackPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BF5E0
		Ram Offset 0x1822c07e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: TrackPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BF660
		Ram Offset 0x1822c0860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: timeVisible
			Type: System.Single
			Default Value: 
	Method: DrawVectorOnScreen:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BEAC0
		Ram Offset 0x1822bfcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
	Method: DrawVectorOnScreen:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BEB30
		Ram Offset 0x1822bfd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Single
			Default Value: 
	Method: DrawString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BE940
		Ram Offset 0x1822bfb40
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
			Default Value: 0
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
		File Offset 0x022BE730
		Ram Offset 0x1822bf930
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
			Name: lifetime
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 0
		Parameter 5:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 6:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawStringOneShot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BE570
		Ram Offset 0x1822bf770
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
			Default Value: 1
		Parameter 5:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 0
		Parameter 6:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 7:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022BE440
		Ram Offset 0x1822bf640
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
		File Offset 0x022BE300
		Ram Offset 0x1822bf500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: center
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
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
