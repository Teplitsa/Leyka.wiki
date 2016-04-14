Код выгрузки пожертвований в Excel по умолчанию предполагает, что файлы будут открываться на Windows. Excel в ней использует кодировку windows-1251, поэтому файлы экспорта кодируются именно в ней.

Чтобы поменять это и кодировать файлы в UTF-8, которую использует MacOS, вам нужно добавить следующий код в файл темы вашего сайта:

    add_filter('leyka_donations_export_content_charset', 'tst_modify_leyka_export_charset');
    function tst_modify_leyka_export_charset($charset) {
        return 'UTF-8';
    }