**Вопрос:** 
мне нужно придумать какую то логику для сбора информации по артистам, т.к. мьюзикбрейнс блокирует часть моих запросов, поэтому я думаю можно придумать какую нибудь проверку на количество записей каждого исполнителя в списке словарей release_gpoups, чтобы оно доходило до какого то конкретного значения, либо собирало все записи что есть в датабазе, а иначе снова отправлялись бы запросы к апи. в общем код должен работать непрерывно, обрабатывать ошибки, при этом не переходя к следующей записи пока не соберет информацию по нужной
**Кусок кода, который посоветовала ИИ:**
```
def retry(url, params, headers, retries=5, base_wait=5.0):
  for attempt in range(retries+1):
    try:
      response = requests.get(url, headers=headers, params=params, timeout=60)
    except requests.exceptions.RequestException as e:
      wait = base_wait * (2 ** attempt)
      time.sleep(wait)
      continue


    if response.status_code in (429, 503):
      if attempt == retries:
        response.raise_for_status()
      retry_after = response.headers.get('Retry-After')
      if retry_after:
        try:
          wait = min(float(retry_after), 60.0)
        except ValueError:
          wait = base_wait * (2 ** attempt)
      else:
        wait = base_wait * (2 ** attempt)

      time.sleep(wait)
      continue

    response.raise_for_status()
    return response
  return response
```
