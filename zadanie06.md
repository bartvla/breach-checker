## Zadanie 1

# Z .lower()
❯ docker compose exec backend pytest -v
=============================================== test session starts ================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                                        [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                   [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                          [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                              [ 50%]
tests/test_check.py::test_uppercase_hash_is_found PASSED                                                     [ 62%]
tests/test_check.py::test_hash_too_short PASSED                                                              [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                    [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                                   [100%]

================================================ 8 passed in 0.04s =================================================

# bez .lower()
❯ docker compose exec backend pytest -v
=============================================== test session starts ================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items

tests/test_check.py::test_leaked_hash_is_found PASSED                                                        [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                   [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                          [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                              [ 50%]
tests/test_check.py::test_uppercase_hash_is_found FAILED                                                     [ 62%]
tests/test_check.py::test_hash_too_short PASSED                                                              [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                    [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                                   [100%]

===================================================== FAILURES =====================================================
___________________________________________ test_uppercase_hash_is_found ___________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:27: AssertionError
============================================= short test summary info ==============================================
FAILED tests/test_check.py::test_uppercase_hash_is_found - assert 400 == 200
=========================================== 1 failed, 7 passed in 0.07s ============================================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"

- testy z zajęć wysyłają tylko skróty pisane małymi literami, więc bez .lower() dają ten sam wynik. Żaden z nich nie sprawdza wielkich liter.

## Zadanie 2
- Curl:
❯ curl -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'

zsh: command not found: #
HTTP 500

- ❯ docker compose ps -a
NAME                        IMAGE                     COMMAND                  SERVICE    CREATED       STATUS                         PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    2 hours ago   Exited (1) 4 seconds ago
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         2 hours ago   Exited (0) About an hour ago
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   2 hours ago   Up 2 hours                     0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

- ❯ docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1
exited 1

## Zadanie 3
- curl przed poprawką
❯ curl http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}

- curl po poprawce
❯ curl http://localhost:8080/nginx.conf
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.31.8</center>
</body>
</html>
