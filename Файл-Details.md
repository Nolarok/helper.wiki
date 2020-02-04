## Файл Details:

В секции @{}, должен использоваться шаблон `_DetailsLayoutStyled.cshtml`

```
@{

    ViewBag.Title = Model.IsIps ? Consts.DemandObjectProduct : Consts.DemandObjectNir;
    var returnUrl = Request.Url.PathAndQuery;
    Layout = "~/Views/Shared/_DetailsLayoutStyled.cshtml";   <=========================== вот тут
}
```
#### @Head (Локальные стили страницы)
```
@section Head {
    <style>
        .contracts .control {  <=== пример
            margin-bottom: 16px;
        }
    </style>
}
```

#### @Breadcrumb (Хлебные крошки)


#### @ActionBar (Строка управления)

Перед копированием проверить: 
* id на элементах,
* значение ссылки,
* иконку (список иконок)
* title и значение в (`<a> *значение* </a>`)

```
@section ActionBar {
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
}
```
#### @TopItems (Статично отображающиеся поля)

Шаблон:
```
@section TopItems {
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
}
```

#### @AuxItems (Поля с переключением видимости / Строка с доп. информацией)

Шаблон (Только инфа о дате и имени)
```
@section AuxItems {
    <div class="aux-info">
        <div class="details-page__collapse-main">
            <div class="details-page__info-user-wrapper">
                <div class="details-page__info-user col-md-4 col-md-offset-8">
                    @Html.Partial("EditorLoginAndDates")
                </div>
            </div>
        </div>
    </div>
}
```

Шаблон (с раскрывающейся панелью):
```
@section AuxItems {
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
}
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