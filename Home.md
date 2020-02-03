## Файл Details:

В секции @{}, должен использоваться шаблон `_DetailsLayoutStyled.cshtml`

```
@{

    ViewBag.Title = Model.IsIps ? Consts.DemandObjectProduct : Consts.DemandObjectNir;
    var returnUrl = Request.Url.PathAndQuery;
    Layout = "~/Views/Shared/_DetailsLayoutStyled.cshtml";   <=========================== вот тут
}
```
#### @Head (локальные стили страницы)
```
@section Head {
    <style>
        .contracts .control {
            margin-bottom: 16px;
        }
    </style>
}
```

#### @Breadcrumb (хлебные крошки)


#### @ActionBar (Строка управления)

Перед копированием проверить: 
* id на элементах,
* значение ссылки,
* иконку (список иконок)
* title и значение в (`<a> *значение* </a>`)

```
 <ul class="nav navbar-nav navbar-right">
        <li>
            <a 
                class="btn details-page__button"
                role="button"
                @Helpers.DisabledHref(!IsAdminOrOper, Url.Action("Edit", new { id = Model.ID }))
                title="Редактировать"
            >
                @Html.Raw(File.ReadAllText(Server.MapPath("~/Images/editing.svg")))
                Редактировать
            </a>
        </li>
    </ul>
```
#### @TopItems (Статично отображающиеся поля)

Шаблон:
```
   <div class="details-page__form" style="flex-direction: column">
        <div class="row">
            <div class="col-md-4">
                <div class="form-group"></div>
            </div>
            <div class="col-md-4">
                <div class="form-group"></div>
            </div>
            <div class="col-md-4">
                <div class="form-group"></div>
            </div>
        </div>
    </div>
```

#### @AuxItems (Поля с переключением видимости / Строка с доп. информацией)

Шаблон (Только инфа о дате и имени)
```
    <div class="aux-info">
        <div class="details-page__collapse-main">
            <div class="details-page__info-user-wrapper">
                <div class="details-page__info-user col-md-4 col-md-offset-8">
                    @Html.Partial("EditorLoginAndDates")
                </div>
            </div>
        </div>
    </div>
```

Шаблон (с раскрывающейся панелью):
```
    <div class="aux-info">
        <div id="demo" class="collapse">
            <div class="container-fluid details-page__container-body-info">
                <div class="form-horizontal details-page__form">
                    <div class="col-md-4">
                        <div class="form-group"></div>                        
                    </div>
                    <div class="col-md-4">
                        <div class="form-group"></div>
                    </div>
                    <div class="col-md-4">
                        <div class="form-group"></div>
                    </div>
                </div>
            </div>
        </div>

        <div class="details-page__collapse-main">
            <button class="btn btn-block details-page__button-collapse collapsed" data-toggle="collapse" data-target="#demo">
                <span class="details-page__collapse-icon">
                    @Html.Raw(File.ReadAllText(Server.MapPath("~/Images/collapse-icon.svg")))
                </span>
                <div class="details-page__info-user col-md-4 col-md-offset-8">
                    @Html.Partial("EditorLoginAndDates")
                </div>
            </button>
        </div>
    </div>
```
Шаблон (с раскрывающейся панелью c [группировками](http://77.246.234.18:50080/Fap/Requirements/DemandObject/Details/825)):
```
... (см. шаблон выше)
<div class="form-horizontal details-page__form">
    <div class="col-md-4">
          <div class="group">   <===== группировка
              <h3 class="group__title">Реализация объекта требования</h3> <====== заголовок
              <div class="form-group">
              <div class="form-group">
          </div>          
    </div>
    <div class="col-md-4">
        <div class="form-group"></div>
    </div>
</div>               
...
```

## Файлы Create, Edit:

```
<div class="pane form-fields">
    @using (Html.FapBeginForm())
    {
        <div class="form-group-fields">
            @Html.AntiForgeryToken()
            @Html.EditorForModel()
        </div>
        @Html.Partial("SaveCancelButtons", "5")
    }
</div>
```

## Файлы шаблонов для редактирования:

### Сетка:
```
<div class="row">
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
</div>
```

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