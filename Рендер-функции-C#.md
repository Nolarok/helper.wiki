### Рендер функции C#

#### FapEditorFor (input[text] / textarea)

*  arg1: фун-я возвращающая ссылку на поле модели
*  arg2: boolean, только чтение (false по умолчанию)

 Если вместо input[text] выводится textarea, убери св-во [DataType(DataType.MultilineText)] в модели.

Пример:
```
@Html.FapEditorFor(model => model.NUMBER)
```

#### FapEditorFor (Селект в модалке)
* arg1: фун-я возвращающая ссылку на поле модели содержащее label
* arg2: фун-я возвращающая ссылку на поле модели содержащее id записи
* arg3: ID кнопки редактирования
* arg4: ID кнопки удаления

Пример:
```
@Html.FapSelectEditorFor(model => model.EA_SYS_SOFT_NAME, model => model.EA_SYS_SOFT_ID, "editSoftBtn", "removeSoftBtn")
```

#### FapCheckboxFor (Чек-бокс)

* arg1: фун-я возвращающая ссылку на поле модели
* arg2: boolean, только чтение (false по умолчанию)

Пример:
```
@Html.FapCheckboxFor(model => model.NUMBER)
```

#### FapDropDownFor (Дропдаун)

* arg1: фун-я возвращающая ссылку на поле модели
* arg2: настройки раскрывающегося списка Kendo, см. [документацию](https://docs.telerik.com/aspnet-mvc/api/Kendo.Mvc.UI.Fluent/DropDownListBuilder)
* arg3?: boolean, только чтение
* arg4: строка, лейбл для "Запись не выбрана"

Пример:
```
@Html.FapDropDownFor(e => e.NtpTypeId, f => f
	.DataTextField("NAME")
	.DataValueField("ID")
	.DataSource(source => { source.Read(read => { read.Action("ListNtpType", "Dict", new { area = "" }); }); })
	.Events(e => e.Change("ntpChanged"))
)
```

#### FapDisplayFor (Вывод значения)

* arg1: фун-я возвращающая ссылку на поле модели
* arg2: url (строка), делает поле ссылкой (обычно генерится из функцией Url.Action)
* arg3: boolean, есть ли изображение у поля (хз, откуда он его берет, но вроде бы из предыдущего агрумента)

Пример:
```
@Html.FapDisplayFor(model => model.NAME)
@Html.FapDisplayFor(model => model.RepImageFileName, Url.Action("DownloadRep", "ProvMtr", new { id = Model.Id }), Model.HasRepImage)
@Html.FapDisplayFor(model => model.FileDisplayName, Url.Action("Download", "SubjDistributionObject", new { id = Model.DistributiveId }), Model.CanEdit)
```

#### FapDisplayForValue (Вывод значения, с форматом значения)

* arg1: фун-я возвращающая ссылку на поле модели
* arg2: строка, которая будет подставляться в значение инпута

Пример:
```
@Html.FapDisplayForValue(model => model.ID, "MQ_MANAGER-" + Model.ID)
```

#### Рендер изображения
Пример:
```
@Html.Raw(File.ReadAllText(Server.MapPath("~/Images/collapse-icon.svg")))
```