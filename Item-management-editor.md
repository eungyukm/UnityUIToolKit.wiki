Item management editor
==============================    
01. Editor Extension Authoring      
 - Editor에서만 사용가능한 기능을 활성화 합니다.    

02. ItemDatabase를 아래와 같이 작성합니다.     
```
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns:uie="UnityEditor.UIElements" xsi="http://www.w3.org/2001/XMLSchema-instance" engine="UnityEngine.UIElements" editor="UnityEditor.UIElements" noNamespaceSchemaLocation="../../../../UIElementsSchema/UIElements.xsd" editor-extension-mode="False">
    <Style src="project://database/Assets/Obliy/Editor/ItemDatabase.uss?fileID=7433441132597879392&amp;guid=cfb29ef44a4c9444b8b428913f338b9e&amp;type=3#ItemDatabase" />
    <ui:VisualElement name="Container" style="flex-grow: 1; flex-direction: row; margin-left: 5px; margin-right: 5px; margin-top: 5px; margin-bottom: 5px;">
        <ui:VisualElement name="ItemsTab" style="width: 25%; height: auto;">
            <ui:VisualElement name="Header" style="flex-direction: row;">
                <ui:Label text="Items" display-tooltip-when-elided="true" style="flex-grow: 1; font-size: 24px;" />
                <ui:Button text="+" display-tooltip-when-elided="true" name="Btn_AddItem" />
            </ui:VisualElement>
        </ui:VisualElement>
        <ui:VisualElement style="margin-left: 2px; margin-right: 2px;" />
        <ui:ScrollView name="ScrollView_Details" horizontal-page-size="20" vertical-page-size="20" style="width: 75%; color: rgb(255, 255, 255); background-color: rgb(106, 106, 106);">
            <ui:VisualElement name="Header" class="details-header" style="flex-direction: row; align-items: center; background-color: rgb(38, 38, 38);">
                <ui:Label text="Details" display-tooltip-when-elided="true" style="flex-grow: 1; margin-left: 10px; margin-right: 10px; margin-top: 5px; margin-bottom: 5px; -unity-font-style: bold; font-size: 24px;" />
                <ui:Button text="Delete" display-tooltip-when-elided="true" name="Btn_DeleteItem" />
            </ui:VisualElement>
            <ui:VisualElement name="Content" style="flex-grow: 1;">
                <ui:VisualElement name="Row" style="flex-direction: row;">
                    <ui:VisualElement name="Icon" style="width: 122px; height: 122px;" />
                    <ui:VisualElement name="Container" style="flex-grow: 1; margin-left: 5px; margin-right: 5px; margin-top: 5px; margin-bottom: 5px; border-left-width: 1px; border-right-width: 1px; border-top-width: 1px; border-bottom-width: 1px; background-color: rgb(65, 65, 65);">
                        <ui:Label text="General" display-tooltip-when-elided="true" name="Header" binding-path="FriendlyName" class="details-header" />
                        <ui:TextField picking-mode="Ignore" label="Name" name="ItemName" class="unity-base-text-field_input" style="padding-left: 5px; padding-right: 5px; padding-top: 5px; padding-bottom: 5px;" />
                        <ui:DropdownField label="Type" index="-1" choices="System.Collections.Generic.List`1[System.String]" name="ItemType" style="padding-left: 5px; padding-right: 5px; padding-top: 5px; padding-bottom: 5px;" />
                        <uie:ObjectField label="Icon" name="IconPicker" binding-path="Icon" type="UnityEngine.Sprite, UnityEngine.CoreModule" style="padding-left: 5px; padding-right: 5px; padding-top: 5px; padding-bottom: 5px;" />
                    </ui:VisualElement>
                </ui:VisualElement>
                <ui:VisualElement name="Row" style="flex-direction: row;">
                    <ui:VisualElement name="Container" style="flex-grow: 1; margin-left: 5px; margin-right: 5px; margin-top: 5px; margin-bottom: 5px; background-color: rgb(38, 38, 38); border-left-width: 1px; border-right-width: 1px; border-top-width: 1px; border-bottom-width: 1px;">
                        <ui:Label text="Description" display-tooltip-when-elided="true" name="Header" class="details-header" />
                        <ui:TextField picking-mode="Ignore" label="Description" name="Description" multiline="true" class="unity-base-text-field_input" style="flex-grow: 1; flex-direction: column; flex-wrap: wrap; height: 100px;" />
                    </ui:VisualElement>
                </ui:VisualElement>
            </ui:VisualElement>
        </ui:ScrollView>
    </ui:VisualElement>
</ui:UXML>

```     

03. ItemDatabase 코드를 아래와 같이 작성합니다.     
```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using UnityEditor;
using UnityEditor.UIElements;
using UnityEngine;
using UnityEngine.UIElements;

public class ItemDatabase : EditorWindow
{
    private Sprite _defaultItemIcon;

    [MenuItem("Item/Item Database")]
    public static void Init()
    {
        ItemDatabase wnd = GetWindow<ItemDatabase>();
        wnd.titleContent = new GUIContent("Item Database");

        Vector2 size = new Vector2(800, 475);
        wnd.minSize = size;
        wnd.maxSize = size;
    }

    public void CreateGUI()
    {
        var visualTree = AssetDatabase.LoadAssetAtPath<VisualTreeAsset>("Assets/Obliy/Editor/ItemDatabase.uxml");
        VisualElement rootFromUXML = visualTree.Instantiate();
        rootVisualElement.Add(rootFromUXML);

        var styleSheet = AssetDatabase.LoadAssetAtPath<StyleSheet>("Assets/Obliy/Editor/ItemDatabase.uss");
        rootVisualElement.styleSheets.Add(styleSheet);


        _defaultItemIcon =
            (Sprite) AssetDatabase.LoadAssetAtPath("Assets/Obliy/Editor/Sprites/UnknownIcon.png", typeof(Sprite));
    }
}
```     

04. 아이템의 데이터가 될 Scriptableobjects를 생성합니다.     
 - Scriptableobjects는 OnEnable, OnDisable, OnDestroy의 세 가지 콜백을 받습니다.     
```
using System;
using UnityEngine;

[CreateAssetMenu(fileName = "New Item", menuName = "Data/New Item", order = 1)]
public class Item : ScriptableObject
{
    public string ID = Guid.NewGuid().ToString().ToUpper();
    public string FriendlyName;
    public string Description;
    public Categories Category;
    public bool Stackable;
    public int BuyPrice;
    [Range(0, 1)] public float SellPercentage;
    public Sprite Icon;
    public enum Categories
    {
        Food,
        Weapon,
        Junk,
    }
}
```    

05. ItemRow.uxml 생성     
```
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns:uie="UnityEditor.UIElements" xsi="http://www.w3.org/2001/XMLSchema-instance" engine="UnityEngine.UIElements" editor="UnityEditor.UIElements" noNamespaceSchemaLocation="../../../UIElementsSchema/UIElements.xsd" editor-extension-mode="False">
    <ui:VisualElement name="ItemRow" style="justify-content: center; height: 60px;">
        <ui:VisualElement name="Row" style="flex-direction: row; align-items: center;">
            <ui:VisualElement name="Icon" style="width: 55px; height: 55px; background-image: url(&apos;project://database/Assets/Obliy/Editor/Sprites/UnknownIcon.png?fileID=2800000&amp;guid=9eb92037aa60700418f5dd74fe49f9c7&amp;type=3#UnknownIcon&apos;);" />
            <ui:Label text="Unknown" display-tooltip-when-elided="true" name="Name" />
        </ui:VisualElement>
    </ui:VisualElement>
</ui:UXML>
```     

06. ListView 바인딩      
```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using UnityEditor;
using UnityEditor.UIElements;
using UnityEngine;
using UnityEngine.UIElements;

public class ItemDatabase : EditorWindow
{
    private Sprite _defaultItemIcon;
    private static List<Item> _itemDatabase = new List<Item>();

    [MenuItem("Item/Item Database")]
    public static void Init()
    {
        ItemDatabase wnd = GetWindow<ItemDatabase>();
        wnd.titleContent = new GUIContent("Item Database");

        Vector2 size = new Vector2(800, 475);
        wnd.minSize = size;
        wnd.maxSize = size;
    }

    public void CreateGUI()
    {
        var visualTree = AssetDatabase.LoadAssetAtPath<VisualTreeAsset>("Assets/Obliy/Editor/ItemDatabase.uxml");
        VisualElement rootFromUXML = visualTree.Instantiate();
        rootVisualElement.Add(rootFromUXML);

        var styleSheet = AssetDatabase.LoadAssetAtPath<StyleSheet>("Assets/Obliy/Editor/ItemDatabase.uss");
        rootVisualElement.styleSheets.Add(styleSheet);


        _defaultItemIcon =
            (Sprite) AssetDatabase.LoadAssetAtPath("Assets/Obliy/Editor/Sprites/UnknownIcon.png", typeof(Sprite));

        LoadAllItems();
    }
    private void LoadAllItems()
    {
        _itemDatabase.Clear();
    
        string[] allPaths = Directory.GetFiles("Assets/Obliy/Data", "*.asset", SearchOption.AllDirectories);
    
        foreach (var path in allPaths)
        {
            string cleanedPath = path.Replace("\\", "/");
            _itemDatabase.Add((Item)AssetDatabase.LoadAssetAtPath(cleanedPath,typeof(Item)));
        }
    }
}
```     

07. 리스트 뷰 생성    
```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using UnityEditor;
using UnityEditor.UIElements;
using UnityEngine;
using UnityEngine.UIElements;

public class ItemDatabase : EditorWindow
{
    private Sprite _defaultItemIcon;
    private static List<Item> _itemDatabase = new List<Item>();

    private VisualElement _itemsTab;
    private static VisualTreeAsset _itemRowTemplate;
    private ListView _itemListView;
    private float _itemHeight = 60f;

    [MenuItem("Item/Item Database")]
    public static void Init()
    {
        ItemDatabase wnd = GetWindow<ItemDatabase>();
        wnd.titleContent = new GUIContent("Item Database");

        Vector2 size = new Vector2(800, 475);
        wnd.minSize = size;
        wnd.maxSize = size;
    }

    public void CreateGUI()
    {
        var visualTree = AssetDatabase.LoadAssetAtPath<VisualTreeAsset>("Assets/Obliy/Editor/ItemDatabase.uxml");
        VisualElement rootFromUXML = visualTree.Instantiate();
        rootVisualElement.Add(rootFromUXML);

        var styleSheet = AssetDatabase.LoadAssetAtPath<StyleSheet>("Assets/Obliy/Editor/ItemDatabase.uss");
        rootVisualElement.styleSheets.Add(styleSheet);


        _defaultItemIcon =
            (Sprite) AssetDatabase.LoadAssetAtPath("Assets/Obliy/Editor/Sprites/UnknownIcon.png", typeof(Sprite));

        LoadAllItems();
        
        _itemsTab = rootVisualElement.Q<VisualElement>("ItemsTab");
        GenerateListView();
    }
    private void LoadAllItems()
    {
        _itemDatabase.Clear();
    
        string[] allPaths = Directory.GetFiles("Assets/Obliy/Data", "*.asset", SearchOption.AllDirectories);
    
        foreach (var path in allPaths)
        {
            string cleanedPath = path.Replace("\\", "/");
            _itemDatabase.Add((Item)AssetDatabase.LoadAssetAtPath(cleanedPath,typeof(Item)));
        }
    }
    private void GenerateListView()
    {
        Func<VisualElement> makeItem = () => _itemRowTemplate.CloneTree();
    
        Action<VisualElement, int> bindItem = (e, i) =>
        {
            e.Q<VisualElement>("Icon").style.backgroundImage =
                _itemDatabase[i] == null ? _defaultItemIcon.texture : _itemDatabase[i].Icon.texture;
    
            e.Q<Label>("Name").text = _itemDatabase[i].FriendlyName;
        };
    
        _itemListView = new ListView(_itemDatabase, _itemHeight, makeItem, bindItem);
        _itemListView.selectionType = SelectionType.Single;
        _itemListView.style.height = _itemDatabase.Count * _itemHeight;
        _itemsTab.Add(_itemListView);

        _itemListView.onSelectionChange += ListView_OnSelectionChange;
    }
}
```        