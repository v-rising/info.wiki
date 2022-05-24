Type: ProjectM.UI.ActionBarEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:
		UnityEngine.EventSystems.IBeginDragHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IEndDragHandler
		UnityEngine.EventSystems.IDragHandler
		UnityEngine.EventSystems.IDropHandler
		UnityEngine.EventSystems.IPointerClickHandler
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IPointerExitHandler

	Nested Types:
		ProjectM.UI.ActionBarEntry/Data
		ProjectM.UI.ActionBarEntry/UIState

	Static Field: _GetInputMapProfilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IconBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Overlay
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BrokenParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Hotkey
		Type: LocalizedText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CountText
		Type: LocalizedText
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnBeginDragAction
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: OnEndDragAction
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: OnDropAction
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: OnRightClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: OnMiddleClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: OnPointerEnterAction
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: OnPointerExitAction
		Type: System.Action
		Offset in Defining Type: 0x90
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x98
		Has Default: False

	Field: SyncedEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: Sprite_IconBackground_Default
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Sprite_IconBackground_Equipped
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _CurrentUIState
		Type: ProjectM.UI.ActionBarEntry/UIState
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _CurrentItemType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x108
		Has Default: False

	Field: BloodPotionParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x110
		Has Default: False

	Field: BloodPotionImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x118
		Has Default: False

	Field: BloodPotionText
		Type: LocalizedText
		Offset in Defining Type: 0x120
		Has Default: False

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02553130
		Ram Offset 0x182554330
		Virtual Method Slot: 65535

	Method: OnBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025530C0
		Ram Offset 0x1825542c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02553140
		Ram Offset 0x182554340
		Virtual Method Slot: 8

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025531B0
		Ram Offset 0x1825543b0
		Virtual Method Slot: 6

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02553200
		Ram Offset 0x182554400
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02553290
		Ram Offset 0x182554490
		Virtual Method Slot: 10

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025532F0
		Ram Offset 0x1825544f0
		Virtual Method Slot: 11

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02552F90
		Ram Offset 0x182554190
		Virtual Method Slot: 65535

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02553070
		Ram Offset 0x182554270
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02553310
		Ram Offset 0x182554510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.ActionBarEntry/Data
			Default Value: 
		Parameter 1:
			Name: entryIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: UpdateState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025537C0
		Ram Offset 0x1825549c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newState
			Type: ProjectM.UI.ActionBarEntry/UIState
			Default Value: 
		Parameter 1:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
	Method: GetInputFlagFromSlot:
		Accessibility: Private
		Return Type: ProjectM.InputFlag
		File Offset 0x025530B0
		Ram Offset 0x1825542b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02553D20
		Ram Offset 0x182554f20
		Virtual Method Slot: 65535
