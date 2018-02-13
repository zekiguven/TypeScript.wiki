
# TypeScript proje geliştirme
TypeScript ile proje geliştirmek için NodeJS ve Visual Studio Code kurulmalıdır.

## NodeJS işlemleri

NodeJS kurulumu yapıldıktan sonra TypeScript kütüphanesi yüklenir:

    npm -g install typescript

 ## Visiual Studio Code işlemleri
Visual studio kurulumu yapıldıktan sonra aşağıdaki eklentiler kurulur:

 1. TypeScript (TSLint)
 2. HTML (HTML Snippets)

## Proje geliştirme işlemleri

Geliştirme yapılacak dizin içerisinde 
NodeJS configurasyon bilgilerinin -*package.json*- oluşturulması için :

    npm init

VS Code configurasyon bilgilerinin -*tsconfig.json*- oluşturulması için:

    tsc --init
çalıştırılır.

TypeScript (*.ts) dosyalarını derlemek için aşağıdaki komut çalıştırılır:

    tsc dosya.ts
Kurulumları yaptıktan sonra VS Code üzerinde yazılan kodu derlemek için  `Ctrl+Shift+B` tuşlarına basılır.

### Lite-Server'in kurulması
Yazılan kodu test etmek için gerekebilecek basit bir webserverdir.
Kurulum için:

    npm install lite-server --save-dev

Kurulan lite serverin çalıştırılması için : 

    npm run lite-server
   
