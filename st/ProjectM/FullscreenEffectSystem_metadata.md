Type: ProjectM.Sequencer.FullscreenEffectSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.FullscreenEffectSystem/Entry
		ProjectM.Sequencer.FullscreenEffectSystem/Active
		ProjectM.Sequencer.FullscreenEffectSystem/FadeOut

	Field: _Entries
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastFrameEntries
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Active
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Active>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _FadingOut
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/FadeOut>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _VolumeParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Volumes
		Type: System.Collections.Generic.List`1<UnityEngine.Rendering.Volume>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048FD4D0
		Ram Offset 0x1848fe0d0
		Virtual Method Slot: 5

	Method: AddFullscreenEffect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048FD330
		Ram Offset 0x1848fdf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.Sequencer.FullscreenEffectSystem/Entry
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048FD6E0
		Ram Offset 0x1848fe2e0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048FD790
		Ram Offset 0x1848fe390
		Virtual Method Slot: 13

	Method: SortEntriesByImportance:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x048FE130
		Ram Offset 0x1848fed30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Sequencer.FullscreenEffectSystem/Entry
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Sequencer.FullscreenEffectSystem/Entry
			Default Value: 
	Method: EntryExistsThisFrame:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048FD3A0
		Ram Offset 0x1848fdfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.Sequencer.FullscreenEffectSystem/Entry
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
